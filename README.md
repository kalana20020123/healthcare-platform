================================================================================
                    HEALTHCARE PLATFORM - DEPLOYMENT GUIDE
================================================================================

PROJECT: AI-Enabled Smart Healthcare Appointment & Telemedicine Platform
ARCHITECTURE: Microservices with Docker & Kubernetes
FRONTEND: Next.js 14 (React)
BACKEND: Node.js, Express.js, MongoDB

================================================================================
                         PREREQUISITES
================================================================================

1. Install Docker Desktop (with Kubernetes enabled)
   Download: https://www.docker.com/products/docker-desktop/

2. Install Node.js (v18 or higher)
   Download: https://nodejs.org/

3. Install Git
   Download: https://git-scm.com/

4. Install kubectl (for Kubernetes)
   https://kubernetes.io/docs/tasks/tools/

================================================================================
                     ENVIRONMENT VARIABLES
================================================================================

Create a `.env` file in the project root directory:

---------------------------------------------------------------------------
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production

# MongoDB Connection Strings (Docker internal)
PATIENT_DB_URL=mongodb://patient-db:27017/patientdb
DOCTOR_DB_URL=mongodb://doctor-db:27017/doctordb
APPOINTMENT_DB_URL=mongodb://appointment-db:27017/appointmentdb
PAYMENT_DB_URL=mongodb://payment-db:27017/paymentdb
NOTIFICATION_DB_URL=mongodb://notification-db:27017/notificationdb

# Stripe Payment (Sandbox - use test keys)
STRIPE_SECRET_KEY=sk_test_your_stripe_test_key
STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key

# Agora Video SDK
AGORA_APP_ID=your_agora_app_id
AGORA_APP_CERTIFICATE=your_agora_certificate

# Email (Gmail App Password)
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_specific_password

# Twilio SMS (Optional)
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1234567890

# OpenAI API Key (for AI Symptom Checker)
OPENAI_API_KEY=sk_your_openai_key

# Service URLs
PATIENT_SERVICE=http://patient-service:3001
DOCTOR_SERVICE=http://doctor-service:3002
APPOINTMENT_SERVICE=http://appointment-service:3003
PAYMENT_SERVICE=http://payment-service:3004
NOTIFICATION_SERVICE=http://notification-service:3005
AI_SERVICE=http://ai-symptom-checker:3006
---------------------------------------------------------------------------

================================================================================
                    DEPLOYMENT WITH DOCKER COMPOSE
================================================================================

STEP 1: Clone the Repository
--------------------------------------------------------------------------------
git clone https://github.com/[YOUR_USERNAME]/healthcare-platform.git
cd healthcare-platform

STEP 2: Create .env File
--------------------------------------------------------------------------------
Copy the environment variables above into a .env file in the project root.

STEP 3: Build and Run All Services
--------------------------------------------------------------------------------
docker-compose up -d --build

This will build and start:
- 6 MongoDB databases (patient-db, doctor-db, appointment-db, etc.)
- 6 Microservices (patient, doctor, appointment, payment, notification, AI)
- API Gateway (port 8080)
- RabbitMQ (message broker)
- Frontend (Next.js, port 3000)

STEP 4: Verify All Services are Running
--------------------------------------------------------------------------------
docker-compose ps

Expected output: All services should show "Up" status.

STEP 5: Access the Application
--------------------------------------------------------------------------------
Frontend:           http://localhost:3000
API Gateway:        http://localhost:8080
API Gateway Health: http://localhost:8080/health
RabbitMQ Manager:   http://localhost:15672 (admin/admin123)

STEP 6: View Logs
--------------------------------------------------------------------------------
# View all logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f patient-service
docker-compose logs -f api-gateway

STEP 7: Stop All Services
--------------------------------------------------------------------------------
docker-compose down

# Remove volumes (clear database data)
docker-compose down -v

================================================================================
                    DEPLOYMENT WITH KUBERNETES
================================================================================

STEP 1: Enable Kubernetes in Docker Desktop
--------------------------------------------------------------------------------
Settings → Kubernetes → Enable Kubernetes → Apply & Restart

STEP 2: Apply Namespace
--------------------------------------------------------------------------------
kubectl apply -f kubernetes/namespace.yaml

STEP 3: Apply Secrets and ConfigMaps
--------------------------------------------------------------------------------
kubectl apply -f kubernetes/secrets.yaml
kubectl apply -f kubernetes/configmaps.yaml

STEP 4: Deploy Databases
--------------------------------------------------------------------------------
kubectl apply -f kubernetes/mongodb/

STEP 5: Deploy Microservices
--------------------------------------------------------------------------------
kubectl apply -f kubernetes/patient-service/
kubectl apply -f kubernetes/doctor-service/
kubectl apply -f kubernetes/appointment-service/
kubectl apply -f kubernetes/payment-service/
kubectl apply -f kubernetes/notification-service/
kubectl apply -f kubernetes/ai-service/
kubectl apply -f kubernetes/api-gateway/
kubectl apply -f kubernetes/frontend/

STEP 6: Check Deployment Status
--------------------------------------------------------------------------------
kubectl get all -n healthcare-platform

STEP 7: Access via Port Forward
--------------------------------------------------------------------------------
# API Gateway
kubectl port-forward -n healthcare-platform svc/api-gateway 8080:8080

# Frontend
kubectl port-forward -n healthcare-platform svc/frontend 3000:3000

STEP 8: Apply Ingress (Optional - for production)
--------------------------------------------------------------------------------
kubectl apply -f kubernetes/ingress.yaml

# Add to hosts file (Windows: C:\Windows\System32\drivers\etc\hosts)
127.0.0.1 healthcare-platform.local

# Access at: http://healthcare-platform.local

STEP 9: Delete Kubernetes Deployment
--------------------------------------------------------------------------------
kubectl delete namespace healthcare-platform

================================================================================
                    TESTING THE APPLICATION
================================================================================

1. REGISTER A PATIENT
   - Go to: http://localhost:3000/register
   - Fill in: Name, Email, Password (min 6 chars), Role: Patient
   - Submit → Redirected to Patient Dashboard

2. REGISTER A DOCTOR
   - Go to: http://localhost:3000/register
   - Fill in: Name, Email, Password, Role: Doctor
   - Add: Specialty, Qualifications, Experience, Consultation Fee
   - Wait for admin verification

3. ADMIN VERIFICATION
   - Login as Admin (email: admin@healthcare.com, password: admin123)
   - Go to Admin Dashboard → Doctors → Verify Doctor

4. DOCTOR LOGIN & SET AVAILABILITY
   - Login with doctor credentials
   - Go to Availability → Add Time Slots (e.g., Mon-Fri, 9 AM - 5 PM)

5. PATIENT BOOK APPOINTMENT
   - Login as patient
   - Search doctors by specialty
   - Select doctor and available time slot
   - Enter reason for visit
   - Make payment (use test card: 4242 4242 4242 4242)
   - Appointment confirmed

6. DOCTOR ACCEPT APPOINTMENT
   - Login as doctor
   - Go to Appointments → Pending
   - Click Accept → Appointment confirmed

7. VIDEO CONSULTATION
   - At scheduled time, doctor clicks "Start Consultation"
   - Patient joins video call
   - After consultation, doctor issues prescription

8. VIEW PRESCRIPTION
   - Patient logs in → My Prescriptions
   - View/download prescription PDF

================================================================================
                    API ENDPOINTS (TESTING WITH CURL)
================================================================================

# Health Check
curl http://localhost:8080/health

# Register Patient
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"password123","role":"patient"}'

# Login
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"password123"}'

# Get Doctor List (Authenticated)
curl -X GET http://localhost:8080/api/appointments/doctors/search?specialty=Cardiology \
  -H "Authorization: Bearer YOUR_TOKEN"

# Book Appointment
curl -X POST http://localhost:8080/api/appointments/book \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"doctorId":"doctor_id","date":"2024-12-25","time":"10:00","reason":"Chest pain"}'

================================================================================
                    TROUBLESHOOTING
================================================================================

ISSUE: MongoDB connection timeout
SOLUTION: Wait 10 seconds after starting containers before testing

ISSUE: Port already in use
SOLUTION: Change ports in docker-compose.yml or stop conflicting services

ISSUE: Docker build fails
SOLUTION: docker-compose build --no-cache [service_name]

ISSUE: Kubernetes pods not starting
SOLUTION: kubectl describe pod [pod_name] -n healthcare-platform

ISSUE: Frontend can't connect to API
SOLUTION: Check NEXT_PUBLIC_API_URL in frontend/.env.local

================================================================================
                    CONTACT & SUPPORT
================================================================================

For issues, contact the development team:
- Team Lead: [NAME] - [EMAIL]
- GitHub Issues: https://github.com/[USERNAME]/healthcare-platform/issues

================================================================================
