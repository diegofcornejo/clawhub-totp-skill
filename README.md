# TOTP Verification Skill for OpenClaw

Secure OTP verification using TOTP (Time-based One-Time Password) for sensitive operations.

### Problem
- Need to protect sensitive operations (.env access, gateway restarts, etc.)
- Simple PIN is static and less secure
- Wanted TOTP like Google Authenticator

### Solution
- Implemented TOTP verification using `otplib`
- Secret stored in `.env` as `TOTP_SECRET`
- 1-minute tolerance for time drift (window: 2)
- Integration with agent decision flow

### Files Created
1. **`SKILL.md`** - Skill definition and documentation
2. **`scripts/generate-secret.js`** - Generate new secret and QR
3. **`scripts/verify.js`** - Verify OTP tokens
4. **`package.json`** - Dependencies

## How It Works

### Flow
1. **User requests sensitive operation** (e.g., "show OPENCLAW_GATEWAY_TOKEN")
2. **Agent responds** "OK, dime el OTP"
3. **User provides 6-digit code** from Google Authenticator/Authy
4. **Agent verifies** using `scripts/verify.js`
5. **If valid** → proceed with operation
6. **If invalid** → deny access

### Verification Command
```bash
TOTP_SECRET=your_secret node scripts/verify.js 123456
```

## Setup for New Installation

1. **Install skill:**
   ```bash
   cp -r skills/totp-verification /path/to/new/workspace/skills/
   ```

2. **Install dependencies:**
   ```bash
   cd skills/totp-verification
   npm install
   ```

3. **Generate secret:**
   ```bash
   node scripts/generate-secret.js
   ```

4. **Add to `.env`:**
   ```env
   TOTP_SECRET=KEWQOGQ5LBNCQCI4
   ```

5. **Configure authenticator app** with the secret or QR.

## Integration Points

The agent should call OTP verification when:

### Always (no exceptions):
- `.env` variable requests
- `openclaw.json` content requests

### When in doubt about identity:
- Gateway restarts
- Backup deletions
- Critical configuration changes
- External API key operations

## Security Configuration

- **Window:** 2 (1 minute tolerance)
- **Algorithm:** SHA1
- **Digits:** 6
- **Period:** 30 seconds
- **Secret encoding:** Base32
- **Storage:** `.env` file (already protected)

## Testing

Current test secret: `KEWQOGQ5LBNCQCI4`

To test:
```bash
# Get current token from your app
TOTP_SECRET=KEWQOGQ5LBNCQCI4 node scripts/verify.js <your-token>
```

## Notes

- Time sync is important! Enable "network time" on phones
- If tokens don't match, check secret character-by-character
- Window can be adjusted in `scripts/verify.js` (line 8)

## Credits

Built by Draken 🐉 for Diego's OpenClaw instance.
Based on `otplib` npm package.