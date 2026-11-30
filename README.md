# RoadGuard AI

<p align="center">
  <strong>AI-assisted pothole reporting and municipal complaint management</strong><br/>
  Helping citizens report road damage with images and location details, while giving municipal teams tools to review and manage complaints.
</p>

<p align="center">
  <a href="https://road-guard-ai-eta.vercel.app">Live Demo</a> ·
  <a href="https://github.com/Anuj20458/RoadGuard-AI">Source Code</a>
</p>

---

## Overview

RoadGuard AI is a web application built around a simple civic workflow: a citizen reports a road issue, the report is stored with supporting information, and authorized municipal users can review and manage its progress.

The project combines image-based pothole detection with location-aware complaint submission and role-based dashboards. It is designed for an India-focused use case, with local language and regional formatting support.

## Key capabilities

- **Citizen accounts:** registration, sign-in, and a citizen dashboard.
- **Complaint submission:** submit a road issue with a description, road image, and location.
- **AI-assisted pothole detection:** sends eligible complaint images to a Roboflow inference model and displays the model's detections.
- **Complaint tracking:** view submitted complaints and their current status.
- **Role-based workflows:** separate experiences for citizen, admin, and worker roles.
- **Municipal management:** admin and worker dashboards support complaint review and status handling.
- **Location support:** map-based location selection using Leaflet and OpenStreetMap.
- **India localization:** English, Hindi, and Punjabi interface support, with India-oriented location and regional formatting.

> **AI limitation:** pothole detection depends on the configured Roboflow model and the quality/content of the submitted image. The model can miss visible potholes or return no detections. A result with no detection should not be treated as proof that a road is safe; reports may require human review.

## Technology stack

| Area | Technology |
| --- | --- |
| Application | Next.js App Router, React, JavaScript |
| Styling | Tailwind CSS |
| Database | MongoDB Atlas, Mongoose |
| Authentication | JWT sessions with secure cookies, bcryptjs |
| Image storage | Cloudinary |
| Computer vision | Roboflow hosted inference |
| Maps | Leaflet, React Leaflet, OpenStreetMap |
| Validation and forms | Zod, React Hook Form |
| Deployment | Vercel |

## Application structure

The project uses the Next.js App Router and keeps application code under `src/`.

```text
src/
├── app/
│   ├── api/             # Server API routes
│   ├── admin/           # Admin application routes
│   ├── dashboard/       # Citizen dashboard routes
│   ├── login/           # Sign-in
│   ├── register/        # Citizen registration
│   └── worker/          # Worker application routes
├── components/
│   ├── auth/            # Authentication UI
│   └── dashboard/       # Dashboard and complaint UI
└── lib/                 # Database, auth, storage and AI helpers
```

## Run locally

### Prerequisites

- Node.js (use a current LTS release)
- npm
- A MongoDB database (MongoDB Atlas is supported)
- Cloudinary credentials for image storage
- Roboflow credentials and a configured pothole model for AI inference

### 1. Clone the repository

```bash
git clone https://github.com/Anuj20458/RoadGuard-AI.git
cd RoadGuard-AI
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root. Add the values for the services you have configured:

```env
MONGODB_URI=
JWT_SECRET=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

ROBOFLOW_API_KEY=
ROBOFLOW_MODEL_ID=
ROBOFLOW_MODEL_VERSION=
ROBOFLOW_CONFIDENCE_THRESHOLD=0.25
```

Keep secrets on the server. Do not commit `.env.local`, API keys, database credentials, or production secrets. Use strong, unique values for deployment environment variables as well.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production server |
| `npm run lint` | Run ESLint |
| `npm run test:db` | Test the MongoDB connection |
| `npm run bootstrap:admin` | Run the admin bootstrap script |

## AI detection workflow

1. A citizen selects or uploads a road image as part of a complaint.
2. The image is stored in Cloudinary.
3. The server sends the eligible image to the configured Roboflow model.
4. The inference response is processed for pothole detections and confidence values.
5. The result is associated with the complaint workflow for review.

AI output is decision support, not a guaranteed diagnosis of road conditions. Detection quality depends on the model and input image; manual review remains important.

## Deployment

The current hosted application is available at:

**[https://road-guard-ai-eta.vercel.app](https://road-guard-ai-eta.vercel.app)**

For Vercel deployment, configure the required environment variables in the project's Vercel settings. MongoDB Atlas network access must also permit connections from the deployment environment. Never expose credentials in client-side code or repository files.

## Project status and future improvements

RoadGuard AI is an academic full-stack project and is being developed iteratively. Areas for continued improvement include:

- Expanding and evaluating the pothole image dataset to improve detection recall.
- Adding stronger human-review and correction workflows for missed detections.
- Improving automated tests and monitoring for production services.
- Refining accessibility, localization coverage, and mobile usability.

## Contributing

This repository is currently maintained as a student project. Suggestions and issue reports are welcome. Please open an issue describing the problem or proposed improvement before making substantial changes.

## License

No open-source license has been added yet. Unless a license is included in this repository, the default copyright rules apply and reuse is not automatically granted.
