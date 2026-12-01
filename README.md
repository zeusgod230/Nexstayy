# NexStay

Hostel management system for college campuses. Students, wardens and admins each get their own portal for room allotment, gate passes, complaints and fee payments, replacing paper registers and spreadsheets.

![NexStay landing page](https://res.cloudinary.com/dtz0urit6/image/upload/q_auto:best,f_jpg/cloudinary-tools-uploads/zqjpvlrlwxqaqzfcfobs)

**Live demo:** [nexstayy.netlify.app](https://nexstayy.netlify.app/)

## Features

- **Room allotment:** view room and bed availability by block, request allotment or a room change.
- **Gate pass:** students apply online, wardens approve or reject, and the request status is tracked.
- **Complaints:** students raise hostel issues and follow their status until resolved.
- **Fees and fines:** online payment through Razorpay, with a downloadable PDF receipt.
- **Role-based portals:** separate Student, Warden and Admin interfaces with access control on every route.
- **Account security:** JWT sessions in HttpOnly cookies, plus change, forgot and reset password flows over email.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js (App Router), React, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB, Mongoose |
| Auth | JWT in HttpOnly cookies |
| Payments | Razorpay |
| Email | Nodemailer |
| Receipts | jsPDF |

## Project structure

```
Nexstayy/
  client/         Next.js frontend
  server/         Express API
```

## Getting started

Requirements: Node.js 18+, a MongoDB connection string, a Razorpay test account, and SMTP credentials for emails.

```bash
git clone https://github.com/zeusgod230/Nexstayy.git
cd Nexstayy

cd server && npm install
cd ../client && npm install
```

Create `server/.env`:

```env
PORT=5000
MONGODB_URI=
JWT_SECRET=
CLIENT_URL=http://localhost:3000
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
SMTP_HOST=
SMTP_USER=
SMTP_PASS=
```

Create `client/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_RAZORPAY_KEY_ID=
```

Run both servers in separate terminals:

```bash
cd server && npm run dev
cd client && npm run dev
```

The app runs at http://localhost:3000.

## Contributing

Open an issue to discuss a change, then submit a pull request from a feature branch.

## License

MIT. See [LICENSE](./LICENSE).

## Author

Built by [Ansh](https://github.com/zeusgod230).
