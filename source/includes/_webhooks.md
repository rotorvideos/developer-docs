# Webhooks

The Rotor API will fire webhooks to registered endpoints, per application. For example, every time an order is placed in an embeddable, and finalized, a webhook will be sent to the application's registered endpoints, that are subscribed to that event.

## Webhook Endpoints

Rotor needs to know where to send events. You can register multiple webhooks with Rotor by emailing engineering@rotorvideos.com.

You will need to provide the publicly accessible HTTPS URL to your webhook endpoint, and select the type of events you’re receiving in your endpoint.

New endpoints are created with a signing secret, so every delivery to them is signed. See
[Verifying Webhooks](#webhooks-verifying-webhooks) for how to check the signature, and how to turn signing on for an older endpoint.

## Webhook Deliveries

> **Every webhook body has this structure:**

```json
{
  "event": "order.finalized",
  "uuid": "8997ae3c-1d9f-4421-9064-c2a8ab386fa0",
  "payload": {}
}
```

Rotor sends each webhook as an HTTPS `POST` with a JSON body:

| Field   | Description                                                                             |
|---------|-----------------------------------------------------------------------------------------|
| event   | The name of the event                                                                   |
| uuid    | Identifies this delivery. It stays the same when Rotor retries the delivery             |
| payload | The data for the event, described under [Webhook Events](#webhooks-webhook-events)               |

Respond with a `2xx` status within 30 seconds to accept a delivery. What happens otherwise depends on the failure:

| Your endpoint                                      | Rotor                                                                    |
|----------------------------------------------------|--------------------------------------------------------------------------|
| Responds with any other status, or has a TLS error | Retries up to 10 times, at increasing intervals, over about a day and a half |
| Takes longer than 30 seconds                       | Does not retry                                                           |
| Cannot be connected to                             | Does not retry, and disables the endpoint                                |

A disabled endpoint receives nothing, including retries, until you enable it again on the Webhooks page of the
[Partner Dashboard](https://rotorvideos.com/partners). Events that occur while it is disabled are not sent later.

## Verifying Webhooks

> **A signed delivery:**

```http
POST /your/webhook/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: rotor_webhooks/1.0
X-Rotor-Timestamp: 1798000000
X-Rotor-Signature: v1=56e54b1e98d18cf3eff8ea54f61fb16931bd48ccc1cfcce88d3640ae6dd4d5cc

{"event":"rotor.test","uuid":"8997ae3c-1d9f-4421-9064-c2a8ab386fa0","payload":{}}
```

> **Verify in Ruby (Rails):**

```ruby
require 'openssl'

# body must be the raw request body, before any JSON parsing.
timestamp = request.headers['X-Rotor-Timestamp'].to_s
signature = request.headers['X-Rotor-Signature'].to_s
body = request.raw_post

valid = false
if timestamp.match?(/\A[0-9]{1,15}\z/) && signature.match?(/\Av1=[0-9a-f]{64}\z/)
  expected = "v1=#{OpenSSL::HMAC.hexdigest('SHA256', ENV.fetch('ROTOR_WEBHOOK_SECRET'), "#{timestamp}.#{body}")}"
  fresh = (Time.now.to_i - timestamp.to_i).abs <= 300
  valid = fresh && OpenSSL.secure_compare(expected, signature)
end
```

> **Verify in Node.js (Express):**

```javascript
const crypto = require('crypto');

// Register the route with express.raw({ type: 'application/json' }), so that
// req.body is the raw request body (a Buffer), before any JSON parsing.
const rawBody = req.body;
const timestamp = req.get('X-Rotor-Timestamp') || '';
const signature = req.get('X-Rotor-Signature') || '';

let valid = false;
if (/^[0-9]{1,15}$/.test(timestamp) && /^v1=[0-9a-f]{64}$/.test(signature)) {
  const expected = 'v1=' + crypto.createHmac('sha256', process.env.ROTOR_WEBHOOK_SECRET)
    .update(`${timestamp}.`).update(rawBody).digest('hex');
  const fresh = Math.abs(Date.now() / 1000 - Number(timestamp)) <= 300;
  valid = fresh && crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected));
}
```

> **Verify in Python (Flask):**

```python
import hashlib, hmac, os, re, time

# raw_body must be the raw request body (bytes), before any JSON parsing.
raw_body = request.get_data()
timestamp = request.headers.get('X-Rotor-Timestamp', '')
signature = request.headers.get('X-Rotor-Signature', '')

valid = False
if re.fullmatch(r'[0-9]{1,15}', timestamp) and re.fullmatch(r'v1=[0-9a-f]{64}', signature):
    expected = 'v1=' + hmac.new(os.environ['ROTOR_WEBHOOK_SECRET'].encode(),
                                timestamp.encode() + b'.' + raw_body, hashlib.sha256).hexdigest()
    fresh = abs(time.time() - int(timestamp)) <= 300
    valid = fresh and hmac.compare_digest(expected, signature)
```

Your endpoint is publicly accessible, so anyone who learns its URL can send requests to it. Verify the signature to
confirm that a delivery came from Rotor and was not changed on the way, and check the timestamp to reject old deliveries
that someone is replaying.

A signed delivery carries two extra headers:

| Header            | Description                                                                               |
|-------------------|-------------------------------------------------------------------------------------------|
| X-Rotor-Timestamp | When Rotor sent this attempt, in Unix seconds                                             |
| X-Rotor-Signature | The signature version, `v1`, then `=`, then the signature as 64 lowercase hex characters  |

To verify a delivery:

1. Read the raw request body, before any JSON parsing.
2. Join the `X-Rotor-Timestamp` value, a full stop (`.`) and the raw body.
3. Compute the HMAC-SHA256 of that string as lowercase hex, using your signing secret as the key. Use the secret exactly
   as shown in the Partner Dashboard, as text: do not hex-decode it.
4. Compare `v1=` followed by your result with `X-Rotor-Signature`, using a constant-time comparison.
5. Reject the delivery if the signatures differ, if either header is missing, or if the timestamp is more than five
   minutes from your clock.

<aside class="warning">
Verify the body exactly as you received it. Parsing the JSON and serializing it again can change the whitespace, key order
or escaping, and the signature will no longer match.
</aside>

Rotor signs each retry again with a new timestamp, so a genuine retry passes the five-minute check. To handle a delivery
only once, including one replayed within those five minutes, store the `uuid` of each delivery you process and ignore any
you have already seen.

### Check your implementation

The signed delivery shown alongside uses this example secret:

`0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef`

Your code should compute the same signature from it. The body is a single line with no trailing newline. The timestamp is
fixed, so skip the five-minute check for this test.

### Your signing secret

Each endpoint has its own secret. To find it, sign in to the [Partner Dashboard](https://rotorvideos.com/partners) as an
admin of your organization, choose **Webhooks**, then choose the endpoint. The same page lists who generated or rotated
the secret, and when.

Endpoints registered before signing was introduced are not signed until you choose **Generate secret** on that page.
Signing only adds headers, so an endpoint that does not verify them keeps working. Start rejecting unsigned deliveries
only once the endpoint shows as **Signed**.

<aside class="warning">
Treat the signing secret like a password. Keep it on your server, and never put it in client-side code or source control.
</aside>

### Rotate your secret

Choose **Rotate secret** if your secret may have been exposed. The new secret replaces the old one immediately, and Rotor
never signs with both, so update your endpoint straight away.

Until you do, verification fails. Respond to those deliveries with a non-`2xx` status, such as `401`, and Rotor will retry
them, signed with the new secret.

### Send a test webhook

Choose **Test** beside an endpoint on the Webhooks page to send it a `rotor.test` event with an empty `payload`. Only
endpoints subscribed to `rotor.test`, or to all events, receive it.

## Webhook Events

Rotor API will fire webhooks for the following events:

### Event: `order.finalized`

> **An example webhook payload for `order.finalized`**

```json
{
  "event": "order.finalized",
  "uuid": "8997ae3c-1d9f-4421-9064-c2a8ab386fa0",
  "payload": {
    "data": {
      "id": "49951b56-96ca-4bea-8cdb-c6875b33ce72",
      "type":"order",
      "attributes": {
        "title": "Rite - Rotor Pretenders [CANVAS]",
        "order_paid": true,
        "created_at": "2023-06-26T12:17:47.576Z",
        "updated_at": "2023-06-26T12:18:17.215Z",
        "total_credits": 1,
        "remote_user_id": "partner-user-12345",
        "remote_track_id": "partner-track-12345",
        "remote_release_id": "partner-release-12345",
        "assets": {
          "data": [
            {
              "id": "88066362-141b-11ee-a6aa-4e8eb07e0621",
              "type": "render",
              "attributes": {
                "style_used": "High Contrast canvas",
                "error": null,
                "created_at": "2023-06-26T12:18:16.246Z",
                "updated_at":"2023-06-26T12:18:48.828Z",
                "progress":1.0,
                "url": "https://rotorvideos-heroku-production-uploads.storage.googleapis.com/output/1.mp4?1687781928",
                "render_started_at":"2023-06-26T12:18:17.426Z",
                "render_completed_at":"2023-06-26T12:18:48.216Z",
                "specification": {
                  "bitrate": 0,
                  "container":"mp4",
                  "frame_rate":30.0,
                  "output_width":1080,
                  "output_height":1920,
                  "duration":8.0
                }
              }
            }
          ]
        }
      }
    }
  }
}
```
When the renders for the order have been completed and uploaded to the cloud, Rotor marks the order as complete, and triggers `order.finalized`
