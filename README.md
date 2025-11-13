# ConnectSphere - Professional Network Clone

ConnectSphere is a fully featured professional networking platform built with Next.js 14, TypeScript, MongoDB, and Clerk. It recreates the core social experience of LinkedIn while serving as a customized playground for experimenting with content feeds, engagement, and user growth ideas.

## 🌟 Features

- Clerk-powered authentication (Google, GitHub, email/password)
- Create, like, and comment on posts with live engagement counts
- Responsive, accessible UI with Tailwind CSS and shadcn/ui components
- Cloudinary integration for rich media uploads
- Dark/light appearance control via `next-themes`

## 🚀 Getting Started

```bash
git clone <your-repo-url>
cd Linkedin-Clone
npm install
```

Create a `.env.local` file and populate it with your credentials:

```
MONGO_URI=your-mongo-url
CLOUD_NAME=your-cloudinary-name
API_KEY=your-cloudinary-api-key
API_SECRET=your-cloudinary-api-secret
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your-clerk-publishable-key
CLERK_SECRET_KEY=your-clerk-secret-key
```

Then run the development server:

```bash
npm run dev
```

Visit `http://localhost:3000` to explore the experience.

## 🧰 Tech Stack

- Next.js 14
- TypeScript
- Tailwind CSS + shadcn/ui
- Clerk authentication
- MongoDB & Mongoose
- Cloudinary

## 🙌 Credits

Originally inspired by open-source community projects and now customized and maintained by Deepak Polasi Sai. Contributions are welcome via issues and pull requests.
