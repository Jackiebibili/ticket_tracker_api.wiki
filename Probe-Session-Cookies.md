# Top-pick API cookies requirements:
### 1. reese84 (antibot verification; required):
Request URL: https://epsf.ticketmaster.com/eps-d?d=www.ticketmaster.com
Request Method: POST
origin: https://www.ticketmaster.com
referer: https://www.ticketmaster.com/

#### payload structure:
```
{"error",
 "old_token",
 "performance": {"interrogation": number of sec},
 "solution": {"interrogation": {"p": string, "cr": number, "sr": number, "st": number }}}
```
return example:
{"token": string, "renewInSec":number of sec, "cookieDomain":".ticketmaster.com"}
cookie example:
reese84=3:KBtEtAHN9PellENl5jArvQ==:AngWkj8H5gBg2Dj396r7ezmtowgHhqht3Sf7hibyaM+s/BefvijeD0UghpSCC1ZZvzSWPPDoIjQ3/1XW0r6asKld0qrjuzXw7FoF0ywzZBDRvOPP2zCV1+261P+rBQ3244Si5HaywIB5AqujNUZEvyxgIhcSYU1btZy5QQA07q073rroljzbh0uhH1wPS1kjmBBcY/GrXXQYO7/KOQL663QpYluvQvwUIVvC3zL0PXgLKXjWkjuACTd52AVOuiAn0+RUtU6gipUcioN5d42ivhPnXE3drJlhu0jBIV1sFpU7VbBLYYcRuoXImeLuInu1GVaHTQum2+X+3kajnCm/kMY0xyJeidH8yC/fN28qq3OQIrVDC7BfEy0jLaWbn3Gl1G6PQyaVMAFLNX1OoxTYlYthurgncJjCPNIMITJItps=:PYtW0uxIiL357Xh4f2niSqQamXuqmNjSo/1m1oCbK5U=; Path=/; Domain=ticketmaster.com;

#### InterrogateFactory:

window["reese84interrogator"](hash fn, {marks: {total: time in ms}, measures: {}}): void. But the `this` pointer points to object {interrogate: (resolve, reject) => void}

### 2. ku1-vid (optional)
visitor identifier for the communication with Klarna; a random uuid v4 string

### 3. ku1-sid (optional)
session id for the communication with Klarna.

generated on FE based on code
```js
function(t) {
            var e, n = self.crypto || self.msCrypto, r = "_-" + String.fromCharCode(e = 48, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 8, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 7, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1, e += 1);
            t.exports = function(t) {
                t = t || 21;
                for (var e = "", o = n.getRandomValues(new Uint8Array(t)); t--; )
                    // r is essentially "_-0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
                    e += r[63 & o[t]];
                return e
                // e's length is 21
            }
        }
```
ku1-sid=kqVJmAwGkp8fluBq1AJEN; Path=/; Domain=ticketmaster.com; Secure;

cookie example:
ku1-vid=e9d895ff-dab4-62df-c8c0-2c8c14d58d98; Path=/; Domain=ticketmaster.com; Secure;

### 4. BID (optional)
simply visit the event page (GET request) and the response will have a set-cookie field (with BID=xxx)

cookie example:
BID=n-SM3puS3mrVmQJYBP33W29vGmdGUJ66unwM39IH-c74yY3-UnvJCuJqmfcQ_haX-voHYb05AuB756jf


### 5. SID (optional)
simply visit the event page (GET request) and the response will have a set-cookie field (with SID=xxx)

cookie example:
SID=Ik5n2mn_M_pXNi2-V6QcF8It_fz5RVPAMPKWmjOzLw7NLU69tKafeGUZp7cDvf1Lu-244F917nOsfam6; Path=/; Domain=ticketmaster.com; Secure; HttpOnly;


### 6. eps_sid (optional)
simply visit https://epsf.ticketmaster.com/eps-mgr?id=edp and the response will have a set-cookie field (with eps_sid=xxx)

cookie example:
eps_sid=2d32c90ffdd0433887c3f2d6e9277337; Path=/; Domain=ticketmaster.com; HttpOnly;

### 7. TMUO (optional)
simply visit https://identity.ticketmaster.com/tmauthadaptor.js and the response will have a set-cookie field (with TMUO=xxx)

cookie example:
TMUO=west_wyRc0RbIGyLcTU8NmM6GveRII29qNypd/F4AEeyAI+g=; Path=/; Domain=ticketmaster.com; Secure; HttpOnly;

