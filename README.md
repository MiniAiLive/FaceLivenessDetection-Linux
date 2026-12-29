# MiniAiLive Face Liveness Detection SDK for Linux

**Fully on-premise facial biometric SDK for Linux.** The SDK brings together face recognition, face liveness detection, and face attribute analysis in one Linux Server integration.

## Quick start

- [ ] Download the [Latest Full Code SDK (recommended)](https://drive.google.com/file/d/1q6yboTIeCX-UeOq-blvqTLYDYGLcw8q8/view?usp=drive_link).

# MiniAiLive Face Server: VPS Install and Usage Guide

Package: `miniailive-server_3.0.0_amd64.deb`

This installs a face recognition and liveness server that runs in the background and starts on boot. Follow Part 1 in order. Part 2 shows how to use it.

## Before you start

You need:

- An Ubuntu VPS with an Intel/AMD (x86_64) processor
- A user with `sudo` access
- About 2 GB of free disk space (748 MB for the file, 779 MB installed)
- The file `miniailive-server_3.0.0_amd64.deb`

In the commands below, replace `user` with your VPS username and `VPS_IP` with its IP address.

---

# Part 1: Install

## Step 1. Upload the file to the VPS

Run this on the computer that has the `.deb` file, from the folder it is in:

```bash
scp miniailive-server_3.0.0_amd64.deb user@VPS_IP:~/
```

## Step 2. Connect to the VPS

```bash
ssh user@VPS_IP
```

Run all the remaining steps on the VPS unless a step says otherwise.

## Step 3. Check the VPS

```bash
uname -m
df -h /
```

`uname -m` must print `x86_64`. If it prints `aarch64`, stop: this package will not work on that VPS.

## Step 4. Install

```bash
sudo apt update
sudo apt install -y curl
cd ~
sudo apt install ./miniailive-server_3.0.0_amd64.deb
```

Keep the `./` before the file name. These two messages are normal:

- `The home dir ... can't be accessed`
- `Download is performed unsandboxed as root`

If apt says `libc6` is too old, the VPS needs a newer Ubuntu version.

## Step 5. Check that it is running

```bash
systemctl status miniailive-server
```

Look for `active (running)`, then press `q`. If it is not running, see [Troubleshooting](#troubleshooting).

## Step 6. Get the device code

```bash
curl -s http://127.0.0.1:9092/api/v1/license/device-id
```

Example reply:

```json
{"device": "MAIMC.xxxxxxxx"}
```
<img width="815" height="489" alt="002" src="https://github.com/user-attachments/assets/dcd929e5-fc84-4df7-9535-aec4a671e1c6" />

If the connection is refused, wait 10 seconds and try again.

## Step 7. Get a license key

Send the full `MAIMC.` code to the person who gave you this package. You will get back a key that starts with `MAI1.`.

The key works only on this VPS. A key from another machine will be rejected.

## Step 8. Activate the key

Replace `MAI1.your-key` with the real key:

```bash
curl -s -X POST http://127.0.0.1:9092/api/v1/license/activate \
  -H 'Content-Type: text/plain' --data-binary 'MAI1.your-key'
```
<img width="852" height="488" alt="003" src="https://github.com/user-attachments/assets/87b11bdd-ee67-4d5d-8685-cda75b19a43d" />

The reply should contain `"activated": true`. The key is saved, so you only do this once.

## Step 9. Confirm the license

```bash
curl -s http://127.0.0.1:9092/api/v1/health
```

Look for `"licensed": true`. The `recognition` and `liveness` values show which features the key includes.

**The installation is finished.**

---

# Part 2: Use it

## Option A: Web page

The server accepts connections only from the VPS itself, so open a tunnel. Run this on **your own computer** and leave the window open:

```bash
ssh -L 9092:127.0.0.1:9092 user@VPS_IP
```

Then open <http://127.0.0.1:9092> in your browser. You can detect faces, compare two photos, check liveness, and add or identify people.

## Option B: API

Call the API from an application on the same VPS. The base address is:

```
http://127.0.0.1:9092
```

Send images as base64 text inside JSON. The examples use `photo.jpg` and `photo2.jpg` in the current folder.

### Detect faces

Returns face boxes, landmarks, age, gender, pose and quality.

```bash
echo "{\"image\":\"$(base64 -w0 photo.jpg)\"}" > body.json
curl -s -X POST http://127.0.0.1:9092/api/detect \
  -H 'Content-Type: application/json' --data-binary @body.json
```

### Compare two photos

```bash
echo "{\"image\":\"$(base64 -w0 photo.jpg)\",\"other\":\"$(base64 -w0 photo2.jpg)\"}" > body.json
curl -s -X POST http://127.0.0.1:9092/api/verify \
  -H 'Content-Type: application/json' --data-binary @body.json
```

`"matched": true` means a face in the first photo matches one in the second (score of 0.7 or higher).

### Check liveness

```bash
echo "{\"image\":\"$(base64 -w0 photo.jpg)\"}" > body.json
curl -s -X POST http://127.0.0.1:9092/api/liveness \
  -H 'Content-Type: application/json' --data-binary @body.json
```

`"live": true` means every face in the photo looks like a real person (score of 0.6 or higher).

### Add a person

```bash
echo "{\"name\":\"Ada\",\"image\":\"$(base64 -w0 photo.jpg)\"}" > body.json
curl -s -X POST http://127.0.0.1:9092/api/enroll \
  -H 'Content-Type: application/json' --data-binary @body.json
```

The reply includes the person's `id`. If the photo has several faces, the largest one is saved.

### Identify a person

Searches the people you have added.

```bash
echo "{\"image\":\"$(base64 -w0 photo.jpg)\"}" > body.json
curl -s -X POST http://127.0.0.1:9092/api/identify \
  -H 'Content-Type: application/json' --data-binary @body.json
```

For each face, `best` is the closest person. **Accept it only if its `matched` value is `true`**, because the closest person is returned even when the score is low.

### List or remove people

```bash
# List everyone
curl -s -X POST http://127.0.0.1:9092/api/gallery -d '{}'

# Remove one person (use the id from the list)
curl -s -X POST http://127.0.0.1:9092/api/forget -d '{"id":"a1b2c3d4"}'
```

`/api/clear` removes everyone and cannot be undone.

### Handle errors

Many errors come back with HTTP status 200, so always check the reply for an `error` field:

| Error | Meaning |
|---|---|
| `NOT_LICENSED` | No valid key, or the key does not include this feature |
| `NO_FACE` | No face found when adding a person |
| `LICENSE_REJECTED` | The key is wrong or belongs to another machine |
| `BAD_REQUEST` | The JSON or image could not be read (HTTP 400) |

For the other calls, a photo with no face returns an empty `faces` list, not an error.

---

# Security

- **Do not open port 9092 to the internet.** The API has no login. Use the SSH tunnel for the web page, and call the API from your own application on the VPS.
- Enrolled faces are personal data. Get consent where the law requires it, and delete people you no longer need.

# Manage the service

| Task | Command |
|---|---|
| Restart | `sudo systemctl restart miniailive-server` |
| Stop | `sudo systemctl stop miniailive-server` |
| Start | `sudo systemctl start miniailive-server` |
| Live logs (`Ctrl+C` to exit) | `sudo journalctl -u miniailive-server -f` |
| Update | `sudo apt install ./miniailive-server_NEW-VERSION_amd64.deb` |
| Uninstall, keep license and faces | `sudo apt remove miniailive-server` |
| Uninstall and **delete everything** | `sudo apt purge miniailive-server` |

**Change the port:** run `sudo nano /etc/default/miniailive-server`, edit `PORT=9092`, save, then restart the service.

**Back up the license and faces:**

```bash
sudo tar czf ~/miniailive-backup.tar.gz -C /var/lib miniailive-server
```

# Troubleshooting

Start with the logs:

```bash
sudo journalctl -u miniailive-server -n 50 --no-pager
```

| Problem | What to do |
|---|---|
| `Connection refused` | Wait 10 seconds, then check `systemctl status miniailive-server` |
| `Address already in use` in the logs | Another program uses port 9092. Change the port as shown above |
| `Unsupported file` or `Unable to locate package` during install | Run the command from the folder that holds the `.deb`, and keep the `./` |
| `LICENSE_REJECTED` | Repeat Step 6 and check that the key was made for that exact device code |
| Web page does not open | Keep the SSH tunnel window open and use `http://`, not `https://` |

## About MiniAiLive
[MiniAiLive](https://www.miniai.live/) is a leading AI solutions company specializing in computer vision and machine learning technologies. We provide cutting-edge solutions for various industries, leveraging the power of AI to drive innovation and efficiency.

## Contact US
For any inquiries or questions, please contact us on [WhatsApp](https://wa.me/+19162702374).

<p align="center">
<a target="_blank" href="https://t.me/assam38"><img src="https://img.shields.io/badge/telegram-@MiniAiLive-blue.svg?logo=telegram" alt="www.miniai.live"></a>&emsp;
<a target="_blank" href="https://wa.me/+19162702374"><img src="https://img.shields.io/badge/whatsapp-MiniAiLive-blue.svg?logo=whatsapp" alt="www.miniai.live"></a>&emsp;
</p>
