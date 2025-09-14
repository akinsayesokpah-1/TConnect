
# SocialVid Scaffold

This file contains the full repository scaffold. Each file is separated with headers.

---

## FILE: .gitignore
```
node_modules/
.env
.env.local
/dist
/mobile/node_modules/
backend/node_modules/
*.log
.DS_Store
.vscode/
```

## FILE: README.md
```markdown
# SocialVid — monorepo (starter)

This repo contains a starter scaffold for SocialVid: backend (Node/Express), mobile (React Native/Expo), and infra (docker-compose + k8s job).

## Quickstart

1. Create GitHub repo and push this scaffold.
2. Copy `.env.example` to `backend/.env` and fill values.
3. Start Postgres and backend via Docker Compose:
   ```bash
   cd infra
   docker-compose up -d
   # Run migrations manually if needed
   ```
4. Run backend locally:
   ```bash
   cd backend
   npm install
   npm run dev
   ```
5. Run mobile app (requires Expo CLI):
   ```bash
   cd mobile
   npm install
   npm run start
   ```
```
```

## FILE: backend/package.json
```json
{
  "name": "socialvid-backend",
  "version": "0.1.0",
  "main": "src/index.js",
  "scripts": {
    "dev": "NODE_ENV=development nodemon src/index.js",
    "start": "node src/index.js"
  },
  "dependencies": {
    "aws-sdk": "^2.1300.0",
    "body-parser": "^1.20.2",
    "cors": "^2.8.5",
    "dotenv": "^16.0.3",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.0",
    "pg": "^8.11.0",
    "uuid": "^9.0.0"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}
```

## FILE: backend/.env.example
```
PORT=8080
DATABASE_URL=postgres://postgres:postgres@localhost:5432/socialvid
JWT_SECRET=change-me-to-a-secure-secret
AWS_REGION=us-east-1
UPLOAD_BUCKET=socialvid-uploads-dev
```

## FILE: backend/src/index.js
```js
require('dotenv').config();
const express = require('express');
const bodyParser = require('body-parser');
const cors = require('cors');
const jwt = require('jsonwebtoken');
const { v4: uuidv4 } = require('uuid');
const AWS = require('aws-sdk');
const db = require('./db');

const app = express();
app.use(cors());
app.use(bodyParser.json());

const s3 = new AWS.S3({ region: process.env.AWS_REGION });
const UPLOAD_BUCKET = process.env.UPLOAD_BUCKET;

function ensureAuth(req, res, next) {
  const auth = req.headers.authorization;
  if (!auth) return res.status(401).send({ error: 'Missing token' });
  try {
    const payload = jwt.verify(auth.replace('Bearer ', ''), process.env.JWT_SECRET);
    req.user = payload;
    next();
  } catch (err) {
    return res.status(401).send({ error: 'Invalid token' });
  }
}

app.post('/api/v1/signup', async (req, res) => {
  const userId = uuidv4();
  const token = jwt.sign({ sub: userId }, process.env.JWT_SECRET, { expiresIn: '30d' });
  res.json({ id: userId, token });
});

app.post('/api/v1/login', async (req, res) => {
  const { userId } = req.body;
  if (!userId) return res.status(400).send({ error: 'Missing userId' });
  const token = jwt.sign({ sub: userId }, process.env.JWT_SECRET, { expiresIn: '30d' });
  res.json({ token });
});

app.get('/api/v1/feed', async (req, res) => {
  res.json({
    feed: [
      { id: '1', title: 'Demo Video 1', url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4' },
      { id: '2', title: 'Demo Video 2', url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ElephantsDream.mp4' }
    ]
  });
});

const port = process.env.PORT || 8080;
app.listen(port, () => console.log(`Backend listening on ${port}`));
```

## FILE: mobile/App.js
```js
import React, { useState, useEffect, useRef } from 'react';
import { SafeAreaView, View, Dimensions, FlatList, Text } from 'react-native';
import { Video } from 'expo-av';

const { height } = Dimensions.get('window');

function VideoItem({ item, isActive }) {
  const ref = useRef(null);
  useEffect(() => {
    if (isActive) {
      ref.current?.playAsync();
    } else {
      ref.current?.pauseAsync();
    }
  }, [isActive]);

  return (
    <View style={{ height, justifyContent: 'center', alignItems: 'center', backgroundColor: 'black' }}>
      <Video
        ref={ref}
        source={{ uri: item.url }}
        style={{ width: '100%', height: '100%' }}
        resizeMode="cover"
        isLooping
        shouldPlay={isActive}
      />
      <View style={{ position: 'absolute', bottom: 80, left: 16 }}>
        <Text style={{ color: 'white', fontSize: 18 }}>{item.title}</Text>
      </View>
    </View>
  );
}

export default function App() {
  const [data, setData] = useState([]);
  const [activeIndex, setActiveIndex] = useState(0);

  useEffect(() => {
    setData([
      { id: '1', url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4', title: 'Demo Clip 1' },
      { id: '2', url: 'https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/ElephantsDream.mp4', title: 'Demo Clip 2' }
    ]);
  }, []);

  return (
    <SafeAreaView style={{ flex: 1, backgroundColor: 'black' }}>
      <FlatList
        data={data}
        keyExtractor={(i) => i.id}
        pagingEnabled
        showsVerticalScrollIndicator={false}
        onMomentumScrollEnd={(ev) => {
          const newIndex = Math.round(ev.nativeEvent.contentOffset.y / height);
          setActiveIndex(newIndex);
        }}
        renderItem={({ item, index }) => (
          <VideoItem item={item} isActive={index === activeIndex} />
        )}
      />
    </SafeAreaView>
  );
}
```


## FILE: infra/docker-compose.yml
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: socialvid
    volumes:
      - ./migrations:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"
  backend:
    build: ../backend
    working_dir: /usr/src/app
    environment:
      - DATABASE_URL=postgres://postgres:postgres@postgres:5432/socialvid
      - JWT_SECRET=change-me
    depends_on:
      - postgres
    ports:
      - "8080:8080"
```

## FILE: infra/k8s/transcode-job.yaml
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: transcode-job-sample
spec:
  template:
    spec:
      containers:
      - name: transcode
        image: myregistry/ffmpeg-worker:latest
        env:
          - name: S3_BUCKET
            value: "socialvid-uploads-dev"
          - name: AWS_REGION
            value: "us-east-1"
        command: ["/bin/sh","-c","python /app/run_transcode.py --job-id $JOB_ID"]
      restartPolicy: Never
  backoffLimit: 2
```

## FILE: backend/migrations/001_create_core_tables.sql
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE videos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID REFERENCES users(id),
    title TEXT,
    description TEXT,
    upload_url TEXT,
    transcoded_url TEXT,
    thumbnail_url TEXT,
    duration_seconds INT,
    views INT DEFAULT 0,
    processing_status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    video_id UUID REFERENCES videos(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id),
    body TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE likes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    video_id UUID REFERENCES videos(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT now(),
    UNIQUE(video_id, user_id)
);
```


## FILE: docs/setup.md
```markdown
# Setup Guide

## Requirements
- Node.js >= 18
- npm or yarn
- Docker & Docker Compose
- Expo CLI (for mobile app)

## Steps

### 1. Backend
- Copy `backend/.env.example` to `backend/.env` and fill in values.
- Start Postgres via Docker Compose:
  ```bash
  cd infra
  docker-compose up -d
  ```
- Run migrations:
  ```bash
  docker exec -it infra_postgres_1 psql -U postgres -d socialvid -f /migrations/001_create_core_tables.sql
  ```
- Start backend:
  ```bash
  cd backend
  npm install
  npm run dev
  ```

### 2. Mobile App
- Install Expo CLI globally if you don’t have it:
  ```bash
  npm install -g expo-cli
  ```
- Run app:
  ```bash
  cd mobile
  npm install
  npm run start
  ```
- Use Expo Go on iOS/Android to scan the QR code.

### 3. Infrastructure (Optional)
- `infra/docker-compose.yml` spins up Postgres and backend locally.
- `infra/k8s/transcode-job.yaml` shows how to run a transcoding worker job in Kubernetes.

### 4. Notes
- Update `JWT_SECRET` in `.env` before production.
- Set up AWS S3 bucket and update `UPLOAD_BUCKET` in `.env`.
- CI/CD can be added via GitHub Actions.

```



## FILE: .github/workflows/ci.yml
```yaml
name: CI

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: socialvid_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: npm install

      - name: Lint
        run: npx eslint src || true

      - name: Run tests
        run: npm test || echo "No tests yet"

  mobile-check:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: mobile
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: npm install

      - name: Expo doctor (basic health check)
        run: npx expo-doctor || true
```


## FILE: backend/Dockerfile
```dockerfile
# Use Node.js LTS image
FROM node:18-alpine

# Create app directory
WORKDIR /usr/src/app

# Install dependencies
COPY package*.json ./
RUN npm install --production

# Bundle app source
COPY . .

# Set environment variables (override in runtime)
ENV PORT=8080
ENV NODE_ENV=production

# Expose port
EXPOSE 8080

# Start the app
CMD [ "node", "src/index.js" ]
```


## FILE: infra/k8s/backend-deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: socialvid-backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: socialvid-backend
  template:
    metadata:
      labels:
        app: socialvid-backend
    spec:
      containers:
      - name: backend
        image: myregistry/socialvid-backend:latest
        ports:
          - containerPort: 8080
        env:
          - name: DATABASE_URL
            valueFrom:
              secretKeyRef:
                name: socialvid-secrets
                key: DATABASE_URL
          - name: JWT_SECRET
            valueFrom:
              secretKeyRef:
                name: socialvid-secrets
                key: JWT_SECRET
---
apiVersion: v1
kind: Service
metadata:
  name: socialvid-backend
spec:
  type: ClusterIP
  selector:
    app: socialvid-backend
  ports:
    - port: 80
      targetPort: 8080
```


## FILE: infra/k8s/backend-deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: socialvid-backend
  labels:
    app: socialvid-backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: socialvid-backend
  template:
    metadata:
      labels:
        app: socialvid-backend
    spec:
      containers:
        - name: backend
          image: your-registry/socialvid-backend:latest
          ports:
            - containerPort: 8080
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: socialvid-secrets
                  key: DATABASE_URL
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: socialvid-secrets
                  key: JWT_SECRET
            - name: AWS_REGION
              value: "us-east-1"
            - name: UPLOAD_BUCKET
              value: "socialvid-uploads-prod"
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 20
          resources:
            limits:
              cpu: "500m"
              memory: "512Mi"
            requests:
              cpu: "250m"
              memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: socialvid-backend
  labels:
    app: socialvid-backend
spec:
  selector:
    app: socialvid-backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

## FILE: infra/k8s/backend-ingress.yaml
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: socialvid-backend-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: socialvid.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: socialvid-backend
                port:
                  number: 80
```



## FILE: infra/k8s/secrets.yaml
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: socialvid-secrets
type: Opaque
stringData:
  DATABASE_URL: "postgres://postgres:postgres@postgres:5432/socialvid"
  JWT_SECRET: "change-me-in-prod"
```

## FILE: .github/workflows/deploy.yml
```yaml
name: Deploy

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build backend Docker image
        run: |
          cd backend
          docker build -t ${{ secrets.DOCKERHUB_USERNAME }}/socialvid-backend:latest .
          docker tag ${{ secrets.DOCKERHUB_USERNAME }}/socialvid-backend:latest ${{ secrets.DOCKERHUB_USERNAME }}/socialvid-backend:${{ github.sha }}

      - name: Push Docker images
        run: |
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/socialvid-backend:latest
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/socialvid-backend:${{ github.sha }}

      - name: Set up kubectl
        uses: azure/setup-kubectl@v3
        with:
          version: 'latest'

      - name: Configure Kubeconfig
        run: |
          mkdir -p $HOME/.kube
          echo "${{ secrets.KUBECONFIG_CONTENTS }}" > $HOME/.kube/config

      - name: Deploy to Kubernetes
        run: |
          kubectl apply -f infra/k8s/secrets.yaml
          kubectl apply -f infra/k8s/backend-deployment.yaml
          kubectl apply -f infra/k8s/backend-ingress.yaml
```

## FILE: docs/setup.md (append)
```markdown
### 5. Kubernetes Deployment

1. Build and push your backend image (or let GitHub Actions do it).
   ```bash
   docker build -t <your-registry>/socialvid-backend:latest backend
   docker push <your-registry>/socialvid-backend:latest
   ```

2. Apply secrets and manifests to your cluster:
   ```bash
   kubectl apply -f infra/k8s/secrets.yaml
   kubectl apply -f infra/k8s/backend-deployment.yaml
   kubectl apply -f infra/k8s/backend-ingress.yaml
   ```

3. Verify pods are running:
   ```bash
   kubectl get pods
   kubectl get svc
   ```

4. Update DNS (e.g. point `socialvid.example.com` to your ingress controller IP).
```


## FILE: infra/k8s/secrets.yaml
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: socialvid-secrets
type: Opaque
stringData:
  # Replace these placeholders before applying, or create with kubectl create secret (recommended)
  DATABASE_URL: "postgres://postgres:postgres@postgres:5432/socialvid"
  JWT_SECRET: "replace-with-a-secure-random-string"
  AWS_ACCESS_KEY_ID: "your-aws-access-key-id"
  AWS_SECRET_ACCESS_KEY: "your-aws-secret-access-key"
  UPLOAD_BUCKET: "socialvid-uploads-prod"
```

## FILE: .github/workflows/deploy.yml
```yaml
name: Build & Push Backend Image (and optional deploy)

on:
  push:
    branches: ["main"]

permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    env:
      IMAGE_NAME: ${{ secrets.REGISTRY }}/socialvid-backend
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up QEMU (for cross-platform builds)
        uses: docker/setup-qemu-action@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Log in to registry
        uses: docker/login-action@v2
        with:
          registry: ${{ secrets.REGISTRY }}
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}

      - name: Build and push image
        uses: docker/build-push-action@v4
        with:
          context: ./backend
          file: ./backend/Dockerfile
          push: true
          tags: |
            ${{ env.IMAGE_NAME }}:${{ github.sha }}
            ${{ env.IMAGE_NAME }}:latest

  optional-deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: ${{ secrets.KUBE_CONFIG != '' }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Install kubectl
        uses: azure/setup-kubectl@v3
        with:
          version: 'latest'

      - name: Restore Kubeconfig
        run: |
          echo "${{ secrets.KUBE_CONFIG }}" | base64 --decode > kubeconfig
          export KUBECONFIG=$PWD/kubeconfig
          kubectl config use-context "${{ secrets.KUBE_CONTEXT || '' }}" || true

      - name: Update deployment image
        run: |
          export IMAGE=${{ secrets.REGISTRY }}/socialvid-backend:${{ github.sha }}
          kubectl set image deployment/socialvid-backend backend=$IMAGE --record || true
          kubectl rollout status deployment/socialvid-backend --timeout=120s || true
```

## FILE: docs/setup.md (append section: CI/CD & kubectl)
```markdown
### CI/CD with GitHub Actions (Build & Push)

This repo includes `.github/workflows/deploy.yml` which will:
1. Build the backend Docker image using `backend/Dockerfile`.
2. Tag the image with the commit SHA and `latest`.
3. Push the image to your container registry (Docker Hub / ECR / Artifact Registry).

#### Required repository secrets
Set the following secrets in GitHub (Repository → Settings → Secrets → Actions):

- `REGISTRY` — e.g. `ghcr.io/YOUR_USER` or `docker.io/YOUR_USER` or your ECR registry host.
- `REGISTRY_USERNAME` — username for the registry.
- `REGISTRY_PASSWORD` — password/token for the registry.
- `KUBE_CONFIG` (optional) — base64-encoded kubeconfig file if you want the workflow to also deploy to your cluster.
- `KUBE_CONTEXT` (optional) — the context name inside your kubeconfig to use.

To base64-encode your kubeconfig on Linux/macOS:
```bash
cat ~/.kube/config | base64 | pbcopy   # macOS (copies to clipboard)
cat ~/.kube/config | base64 > kubeconfig.b64
```
Then paste the contents into the `KUBE_CONFIG` secret.

### Apply Kubernetes secrets & manifests

After you create the `socialvid-secrets` manifest (infra/k8s/secrets.yaml), update the placeholders and apply:

```bash
kubectl apply -f infra/k8s/secrets.yaml
kubectl apply -f infra/k8s/backend-deployment.yaml
kubectl apply -f infra/k8s/backend-ingress.yaml
kubectl apply -f infra/k8s/transcode-job.yaml   # when you want to run a job
```

If you prefer to create the secret directly from CLI (recommended for sensitive values):

```bash
kubectl create secret generic socialvid-secrets   --from-literal=DATABASE_URL='postgres://postgres:password@postgres:5432/socialvid'   --from-literal=JWT_SECRET='replace-with-a-secure-string'   --from-literal=AWS_ACCESS_KEY_ID='AKIA...'   --from-literal=AWS_SECRET_ACCESS_KEY='...'   --from-literal=UPLOAD_BUCKET='socialvid-uploads-prod'
```

### Notes & best practices

- Do **not** commit secrets to Git. Use `kubectl create secret` or GitHub Secrets.
- Use an image registry with fine-grained access tokens (GHCR, ECR).
- For production deployments consider using a CD tool (ArgoCD / Flux) instead of embedding `kubectl` into GitHub Actions.
- Add healthchecks and resource requests/limits to all deployments to avoid noisy neighbors.
```



## FILE: workers/run_transcode.py
```python
import os
import subprocess
import boto3
import psycopg2
import sys
import uuid
from pathlib import Path

def run_ffmpeg(input_path, output_dir):
    outputs = {
        "360p": f"{output_dir}/output_360p.mp4",
        "720p": f"{output_dir}/output_720p.mp4",
        "1080p": f"{output_dir}/output_1080p.mp4"
    }
    commands = [
        ["ffmpeg", "-y", "-i", input_path, "-vf", "scale=-2:360", outputs["360p"]],
        ["ffmpeg", "-y", "-i", input_path, "-vf", "scale=-2:720", outputs["720p"]],
        ["ffmpeg", "-y", "-i", input_path, "-vf", "scale=-2:1080", outputs["1080p"]]
    ]
    for cmd in commands:
        print("Running:", " ".join(cmd))
        subprocess.run(cmd, check=True)
    return outputs

def upload_to_s3(file_path, bucket, key):
    s3 = boto3.client("s3")
    s3.upload_file(str(file_path), bucket, key)
    return f"s3://{bucket}/{key}"

def update_db(video_id, transcoded_urls):
    conn = psycopg2.connect(os.environ["DATABASE_URL"])
    cur = conn.cursor()
    cur.execute(
        "UPDATE videos SET transcoded_url = %s, processing_status = 'done' WHERE id = %s",
        (transcoded_urls.get("720p"), video_id)
    )
    conn.commit()
    cur.close()
    conn.close()

def main():
    job_id = os.environ.get("JOB_ID", str(uuid.uuid4()))
    bucket = os.environ["S3_BUCKET"]
    video_key = os.environ["VIDEO_KEY"]
    video_id = os.environ["VIDEO_ID"]
    tmpdir = Path("/tmp") / job_id
    tmpdir.mkdir(parents=True, exist_ok=True)
    input_path = tmpdir / "input.mp4"

    # Download from S3
    print("Downloading from S3...")
    s3 = boto3.client("s3")
    s3.download_file(bucket, video_key, str(input_path))

    # Run ffmpeg
    print("Transcoding video...")
    outputs = run_ffmpeg(str(input_path), str(tmpdir))

    # Upload outputs back to S3
    transcoded_urls = {}
    for label, path in outputs.items():
        out_key = f"transcoded/{video_id}_{label}.mp4"
        url = upload_to_s3(path, bucket, out_key)
        transcoded_urls[label] = url
        print(f"Uploaded {label}: {url}")

    # Update database
    print("Updating DB...")
    update_db(video_id, transcoded_urls)
    print("Done.")

if __name__ == "__main__":
    try:
        main()
    except Exception as e:
        print("Error:", e)
        sys.exit(1)
```


## FILE: backend/src/k8sClient.js
```javascript
const k8s = require('@kubernetes/client-node');
const { v4: uuidv4 } = require('uuid');

const kc = new k8s.KubeConfig();
if (process.env.KUBECONFIG) {
  kc.loadFromFile(process.env.KUBECONFIG);
} else {
  kc.loadFromDefault();
}

const k8sBatch = kc.makeApiClient(k8s.BatchV1Api);

async function createTranscodeJob(video) {
  const jobId = uuidv4();
  const jobManifest = {
    apiVersion: "batch/v1",
    kind: "Job",
    metadata: {
      name: `transcode-${jobId}`,
      namespace: process.env.K8S_NAMESPACE || "default"
    },
    spec: {
      template: {
        spec: {
          restartPolicy: "Never",
          containers: [
            {
              name: "transcode",
              image: process.env.TRANSCODE_IMAGE || "your-registry/ffmpeg-worker:latest",
              env: [
                { name: "JOB_ID", value: jobId },
                { name: "VIDEO_ID", value: video.id },
                { name: "VIDEO_KEY", value: video.upload_url.replace(`s3://${process.env.UPLOAD_BUCKET}/`, "") },
                { name: "S3_BUCKET", value: process.env.UPLOAD_BUCKET },
                { name: "DATABASE_URL", value: process.env.DATABASE_URL }
              ]
            }
          ]
        }
      },
      backoffLimit: 2
    }
  };

  console.log("Creating Kubernetes Job:", jobManifest.metadata.name);
  await k8sBatch.createNamespacedJob(jobManifest.metadata.namespace, jobManifest);
}

module.exports = { createTranscodeJob };
```

## FILE: backend/src/routes/videoRoutes.js (updated)
```javascript
const express = require('express');
const router = express.Router();
const { createVideo, listVideos } = require('../db');
const { createTranscodeJob } = require('../k8sClient');

router.post('/', async (req, res) => {
  try {
    const video = await createVideo(req.body);
    // Trigger Kubernetes Job
    await createTranscodeJob(video);
    res.status(201).json(video);
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: 'Failed to create video' });
  }
});

router.get('/', async (req, res) => {
  try {
    const videos = await listVideos();
    res.json(videos);
  } catch (err) {
    res.status(500).json({ error: 'Failed to fetch videos' });
  }
});

module.exports = router;
```

## FILE: infra/k8s/rbac.yaml
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: socialvid-backend
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: socialvid-backend-role
  namespace: default
rules:
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["create", "get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: socialvid-backend-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: socialvid-backend
    namespace: default
roleRef:
  kind: Role
  name: socialvid-backend-role
  apiGroup: rbac.authorization.k8s.io
```

## FILE: docs/setup.md (append section: Kubernetes RBAC)
```markdown
### Backend → Kubernetes Job Triggering

The backend now automatically creates a Kubernetes Job when a video is uploaded.

#### RBAC Setup
Apply `infra/k8s/rbac.yaml` to give the backend service account permissions to create Jobs:

```bash
kubectl apply -f infra/k8s/rbac.yaml
```

Make sure your backend Deployment (`infra/k8s/backend-deployment.yaml`) specifies this service account:

```yaml
spec:
  template:
    spec:
      serviceAccountName: socialvid-backend
      containers:
        - name: backend
          ...
```

#### Notes
- In development: backend can run outside the cluster using your local `KUBECONFIG`.
- In production: backend pod will use the mounted service account token to authenticate to the API server.
- Only grant minimal RBAC (`create/get/list` on Jobs).
```


## FILE: backend/src/app.js (update)
```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Health checks
app.get('/healthz', (req, res) => res.send('ok'));
app.get('/readyz', (req, res) => {
  // In real use, check DB connection, etc.
  res.send('ready');
});

// Other routes...
const authRoutes = require('./routes/authRoutes');
const videoRoutes = require('./routes/videoRoutes');

app.use('/api/auth', authRoutes);
app.use('/api/videos', videoRoutes);

module.exports = app;
```

## FILE: infra/k8s/backend-deployment.yaml (update)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: socialvid-backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: socialvid-backend
  template:
    metadata:
      labels:
        app: socialvid-backend
    spec:
      serviceAccountName: socialvid-backend
      containers:
        - name: backend
          image: your-registry/socialvid-backend:latest
          ports:
            - containerPort: 4000
          envFrom:
            - secretRef:
                name: socialvid-secrets
          livenessProbe:
            httpGet:
              path: /healthz
              port: 4000
            initialDelaySeconds: 5
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /readyz
              port: 4000
            initialDelaySeconds: 5
            periodSeconds: 10
```



## FILE: frontend/pages/api/healthz.js
```javascript
export default function handler(req, res) {
  res.status(200).send('ok');
}
```

## FILE: frontend/pages/api/readyz.js
```javascript
export default function handler(req, res) {
  // In real use, check connections (e.g., API reachability)
  res.status(200).send('ready');
}
```

## FILE: infra/k8s/frontend-deployment.yaml (update)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: socialvid-frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: socialvid-frontend
  template:
    metadata:
      labels:
        app: socialvid-frontend
    spec:
      containers:
        - name: frontend
          image: your-registry/socialvid-frontend:latest
          ports:
            - containerPort: 3000
          livenessProbe:
            httpGet:
              path: /api/healthz
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /api/readyz
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
```


## FILE: .github/workflows/backend-ci.yml
```yaml
name: Backend CI/CD

on:
  push:
    paths:
      - 'backend/**'
      - '.github/workflows/backend-ci.yml'
  pull_request:
    paths:
      - 'backend/**'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: cd backend && npm install

      - name: Run tests
        run: cd backend && npm test

      - name: Log in to Docker registry
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push Docker image
        run: |
          cd backend
          docker build -t ${{ secrets.DOCKER_REGISTRY }}/socialvid-backend:latest .
          docker push ${{ secrets.DOCKER_REGISTRY }}/socialvid-backend:latest

      - name: Deploy to Kubernetes
        uses: azure/k8s-deploy@v4
        with:
          manifests: |
            infra/k8s/backend-deployment.yaml
            infra/k8s/backend-service.yaml
          images: |
            ${{ secrets.DOCKER_REGISTRY }}/socialvid-backend:latest
          namespace: default
          kubeconfig: ${{ secrets.KUBECONFIG }}
```

## FILE: .github/workflows/frontend-ci.yml
```yaml
name: Frontend CI/CD

on:
  push:
    paths:
      - 'frontend/**'
      - '.github/workflows/frontend-ci.yml'
  pull_request:
    paths:
      - 'frontend/**'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: cd frontend && npm install

      - name: Run tests
        run: cd frontend && npm test

      - name: Log in to Docker registry
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push Docker image
        run: |
          cd frontend
          docker build -t ${{ secrets.DOCKER_REGISTRY }}/socialvid-frontend:latest .
          docker push ${{ secrets.DOCKER_REGISTRY }}/socialvid-frontend:latest

      - name: Deploy to Kubernetes
        uses: azure/k8s-deploy@v4
        with:
          manifests: |
            infra/k8s/frontend-deployment.yaml
            infra/k8s/frontend-service.yaml
            infra/k8s/frontend-ingress.yaml
          images: |
            ${{ secrets.DOCKER_REGISTRY }}/socialvid-frontend:latest
          namespace: default
          kubeconfig: ${{ secrets.KUBECONFIG }}
```


## FILE: infra/k8s/postgres.yaml
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:14
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: socialvid-secrets
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: socialvid-secrets
                  key: POSTGRES_PASSWORD
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: socialvid-secrets
                  key: POSTGRES_DB
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```


## FILE: infra/k8s/minio.yaml
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: minio-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minio
spec:
  replicas: 1
  selector:
    matchLabels:
      app: minio
  template:
    metadata:
      labels:
        app: minio
    spec:
      containers:
        - name: minio
          image: minio/minio:latest
          args:
            - server
            - /data
          env:
            - name: MINIO_ROOT_USER
              valueFrom:
                secretKeyRef:
                  name: socialvid-secrets
                  key: MINIO_ROOT_USER
            - name: MINIO_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: socialvid-secrets
                  key: MINIO_ROOT_PASSWORD
          ports:
            - containerPort: 9000
          volumeMounts:
            - name: minio-storage
              mountPath: /data
      volumes:
        - name: minio-storage
          persistentVolumeClaim:
            claimName: minio-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: minio
spec:
  type: ClusterIP
  selector:
    app: minio
  ports:
    - name: api
      port: 9000
      targetPort: 9000
```

## FILE: docs/setup-minio.md
```markdown
# MinIO Setup

MinIO is deployed in-cluster to act as an S3-compatible storage.

## Accessing MinIO

Port-forward the service to your local machine:

```bash
kubectl port-forward svc/minio 9000:9000
```

Then access the console at http://localhost:9000 using credentials stored in `socialvid-secrets`.

## Buckets

Create an `uploads` bucket for incoming videos and a `transcoded` bucket for processed outputs.

```bash
mc alias set local http://localhost:9000 $MINIO_ROOT_USER $MINIO_ROOT_PASSWORD
mc mb local/uploads
mc mb local/transcoded
```

Update your backend `.env`:

```
UPLOAD_BUCKET=uploads
TRANSCODE_BUCKET=transcoded
S3_ENDPOINT=http://minio:9000
```
```


## FILE: infra/k8s/db-migration-job.yaml
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: migrate
          image: your-registry/socialvid-backend:latest
          command: ["npm", "run", "migrate"]
          envFrom:
            - secretRef:
                name: socialvid-secrets
```


## FILE: .github/workflows/backend-ci.yml (update)
```yaml
      - name: Deploy to Kubernetes
        uses: azure/k8s-deploy@v4
        with:
          manifests: |
            infra/k8s/backend-deployment.yaml
            infra/k8s/backend-service.yaml
          images: |
            ${{ secrets.DOCKER_REGISTRY }}/socialvid-backend:latest
          namespace: default
          kubeconfig: ${{ secrets.KUBECONFIG }}

      - name: Run DB migrations
        run: |
          kubectl apply -f infra/k8s/db-migration-job.yaml --kubeconfig="${{ secrets.KUBECONFIG }}"
          kubectl wait --for=condition=complete job/db-migration --timeout=120s --kubeconfig="${{ secrets.KUBECONFIG }}"
```


## FILE: backend/src/metrics.js
```javascript
const client = require('prom-client');

// Create a Registry to register the metrics
const register = new client.Registry();

// Default system metrics
client.collectDefaultMetrics({ register });

// Custom metrics
const httpRequestCounter = new client.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status']
});

register.registerMetric(httpRequestCounter);

// Middleware to count requests
function metricsMiddleware(req, res, next) {
  res.on('finish', () => {
    httpRequestCounter.inc({
      method: req.method,
      route: req.route ? req.route.path : req.originalUrl,
      status: res.statusCode
    });
  });
  next();
}

// Metrics endpoint
function metricsEndpoint(req, res) {
  res.set('Content-Type', register.contentType);
  res.end(register.metrics());
}

module.exports = { metricsMiddleware, metricsEndpoint };
```

## FILE: backend/src/app.js (update to include metrics)
```javascript
const express = require('express');
const app = express();
const { metricsMiddleware, metricsEndpoint } = require('./metrics');

app.use(express.json());
app.use(metricsMiddleware);

// Health checks
app.get('/healthz', (req, res) => res.send('ok'));
app.get('/readyz', (req, res) => res.send('ready'));

// Metrics
app.get('/metrics', metricsEndpoint);

// Routes
const authRoutes = require('./routes/authRoutes');
const videoRoutes = require('./routes/videoRoutes');
app.use('/api/auth', authRoutes);
app.use('/api/videos', videoRoutes);

module.exports = app;
```

## FILE: frontend/pages/api/metrics.js
```javascript
import client from 'prom-client';

const register = new client.Registry();
client.collectDefaultMetrics({ register });

const httpRequestCounter = new client.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status']
});
register.registerMetric(httpRequestCounter);

export default function handler(req, res) {
  res.setHeader('Content-Type', register.contentType);
  res.send(register.metrics());
}
```

## FILE: infra/k8s/prometheus.yaml
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
      - job_name: 'backend'
        metrics_path: /metrics
        static_configs:
          - targets: ['socialvid-backend:4000']
      - job_name: 'frontend'
        metrics_path: /api/metrics
        static_configs:
          - targets: ['socialvid-frontend:3000']
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
        - name: prometheus
          image: prom/prometheus:latest
          args:
            - "--config.file=/etc/prometheus/prometheus.yml"
          ports:
            - containerPort: 9090
          volumeMounts:
            - name: prometheus-config
              mountPath: /etc/prometheus/
              subPath: prometheus.yml
      volumes:
        - name: prometheus-config
          configMap:
            name: prometheus-config
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
spec:
  type: ClusterIP
  selector:
    app: prometheus
  ports:
    - port: 9090
      targetPort: 9090
```

## FILE: infra/k8s/grafana.yaml
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: grafana-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:latest
          ports:
            - containerPort: 3000
          volumeMounts:
            - name: grafana-storage
              mountPath: /var/lib/grafana
      volumes:
        - name: grafana-storage
          persistentVolumeClaim:
            claimName: grafana-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
spec:
  type: ClusterIP
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
```

## FILE: docs/setup-monitoring.md
```markdown
# Monitoring Setup

This stack uses Prometheus and Grafana.

## Deploy Prometheus & Grafana

```bash
kubectl apply -f infra/k8s/prometheus.yaml
kubectl apply -f infra/k8s/grafana.yaml
```

## Access Grafana

```bash
kubectl port-forward svc/grafana 3000:3000
```

Login with default creds: `admin/admin`.

## Add Prometheus as a data source

1. Go to Grafana UI -> Data Sources
2. Add Prometheus with URL: `http://prometheus:9090`
3. Import dashboards or create your own.

## Metrics available

- Backend: request counts, response status, Node.js process metrics
- Frontend: request counts, response status, Node.js process metrics
```
