# 05: The CloudFront Script (Partly Run)

`~/mutualok-cloudfront.sh` on the server. It ran on 9 December 2026 with a temporary IAM policy, and
stopped at step 4 because the account was not verified for CloudFront. ✅

It is worth understanding even though it did not finish: it is a compact lesson in CloudFront, S3
access control and firewalls, and it will be needed if you ever switch to CloudFront.

## The temporary permissions it needed
An inline policy `mutualok-TEMP-cloudfront-setup` on `mutualok-api-role`:
- `cloudfront:Create*` (origin access control, header policies, function, distribution), plus `Get*`,
  `List*` and `Describe*`
- `s3:PutBucketPolicy` on `mutualok-web-1` only
- `ec2:Describe*` and authorize/revoke rules on security groups

**Why temporary:** a server's everyday role should hold only what the app needs (least privilege).
Setup powers are added for minutes and then removed. Also, the script deliberately does **not** let
the server change its own IAM role. A server that can widen its own permissions is a classic escalation
risk.

## What each part does

### Step 1: reuse the origin secret
```bash
SECRET=$(aws ssm get-parameter --region $REGION --name /mutualok/ORIGIN_VERIFY --with-decryption --query Parameter.Value --output text)
```
CloudFront would send this value in an `X-Origin-Verify` header. nginx (block A of the services step)
answered requests **only** if the header matched, so nobody could bypass CloudFront by calling the
server's IP directly. ✅ The test at the time: `200` with the header, `403` without.

### Step 2: origin access control (OAC) ✅ created
```bash
aws cloudfront create-origin-access-control --origin-access-control-config \
  '{"Name":"mutualok-web-oac","SigningProtocol":"sigv4","SigningBehavior":"always","OriginAccessControlOriginType":"s3"}'
```
An **OAC** lets CloudFront sign its requests to S3 (SigV4). The bucket can then stay fully private and
allow only "requests signed by *this* distribution".

### Step 3: security headers and the routing function ✅ created
- Two **response headers policies**, `mutualok-builder` (referrer `strict-origin-when-cross-origin`)
  and `mutualok-noreferrer` (`no-referrer`), with HSTS, `frame-ancestors 'none'`, `X-Frame-Options:
  DENY` and `nosniff`. These are the CloudFront equivalent of the nginx snippets.
- The **CloudFront Function** `mutualok-spa` (JavaScript that runs at the edge on every request):
```javascript
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  var hasExt = /\.[A-Za-z0-9]+$/.test(uri);
  if (uri === '/f' || uri.indexOf('/f/') === 0) {
    if (!hasExt) request.uri = '/f/index.html';
  } else if (!hasExt) {
    request.uri = '/index.html';
  }
  return request;
}
```
"A path without a file extension is an app route: serve the app's `index.html`." It does the same
job as nginx's `try_files $uri /index.html`. A CloudFront "custom error page" was avoided on purpose:
it would also have turned the API's real 404 answers into HTML.

### Step 4: two distributions ❌ denied here
The shapes it would have created:

| Distribution | Default (`*`) | Extra paths |
| --- | --- | --- |
| app | S3 `/app` folder via OAC, cache optimised, builder headers, routing function | `/f/*` (S3, no-referrer), `/api/*` and `/v1/*` (EC2, **no cache**, all methods, all headers except Host forwarded, HTTPS-only) |
| admin | S3 `/admin` folder via OAC, no-referrer | `/api/admin/*` (EC2, no cache) |

The EC2 origin used `http-only` on port 80, because a `*.amazonaws.com` name can't get a public
certificate. That unencrypted hop is why CloudFront without a domain was "testing only".

The failure:
```
An error occurred (AccessDenied) when calling the CreateDistribution operation:
Your account must be verified before you can add new CloudFront resources.
```

### Steps 5–6 (never ran)
- **Bucket policy:** allow `s3:GetObject` only when `AWS:SourceArn` is one of the two distributions,
  and deny all non-HTTPS access.
- **Firewall:** remove "port 80 from anywhere" and allow port 80 only from the AWS-managed prefix list
  `com.amazonaws.global.cloudfront.origin-facing` (all CloudFront IP ranges, kept up to date by AWS).

## What changed afterwards
- nginx was rewritten for sslip.io + Let's Encrypt. The `X-Origin-Verify` check was removed, because
  there is no CloudFront in front.
- `ORIGIN_VERIFY` remains in Parameter Store. It is loaded into the API's environment but not used.
  Harmless.

## If you ever resume CloudFront
Don't re-run the script: steps 2–3 would create duplicates. It must be adjusted to **look up** the
existing OAC, policies and function. And with a real domain, use an ACM certificate and HTTPS to the
origin.
