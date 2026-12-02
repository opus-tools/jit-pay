# JIT Pay (demo)

Scan a merchant QR, or enter a phone number, DuitNow ID, bank account or Wise ID. The merchant is paid instantly from the user's own Wise balance. In the background, the user's exchange (Luno or Hata) sells crypto and refills that Wise balance. The platform holds no funds.

Live demo: `https://YOUR-USERNAME.github.io/jit-pay/`

## What is real and what is mocked
- Real code: DuitNow-style QR parsing and checksum check, camera and image QR reading, recipient format checks, quoting, auto top-up rules, order state machine.
- Mocked: exchange sales, Wise transfers, coin prices and balances.

The backend that connects to Luno and Wise lives in the `jit-pay-backend` repo.

## Run locally
Open `index.html` in a browser. The QR reader loads from cdnjs, so an internet connection is needed for scanning.
