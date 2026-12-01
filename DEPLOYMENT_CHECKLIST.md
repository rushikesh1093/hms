# Deployment Checklist for HMS

## Current Setup

### Database (Render PostgreSQL)
- **Service Name**: `hms12`
- **Database Name**: `hms12`
- **User**: `hms12_user`
- **Host**: `dpg-dc7dopetlv9c73e5je50-a`

**Connection Strings:**
- External: `postgresql://hms12_user:2s6jhXNqkWkn70iumpBuIPc28NOmEnPi@dpg-dc7dopetlv9c73e5je50-a/hms12`
- Internal: `postgresql://hms12_user:2s6jhXNqkWkn70iumpBuIPc28NOmEnPi@dpg-dc7dopetlv9c73e5je50-a.oregon-postgres.render.com/hms12` (use this one!)

### Backend (Render Web Service)
- **Service Name**: `hms-backend` (or `hms-backend-5fk4`)
- **URL**: `https://hms-backend-5fk4.onrender.com`
- **Runtime**: Python 3.12
- **Root Directory**: `backend`

### Frontend (Vercel)
- **Framework**: Vite + React
- **Root Directory**: `frontend`
- **API Proxy**: Routes `/api/*` to backend

---

## Render Backend Environment Variables

✅ **Required Variables:**

| Variable | Value | Notes |
|----------|-------|-------|
| `DATABASE_URL` | Use **Internal Database URL** from database Info tab | ⚠️ NO trailing spaces! |
| `ENVIRONMENT` | `production` | Disables demo seeding |
| `SECRET_KEY` | Auto-generated or use `python -c "import secrets; print(secrets.token_urlsafe(64))"` | Min 32 chars |
| `COOKIE_SECURE` | `true` | Required for HTTPS |
| `CORS_ORIGINS` | Your Vercel URL (e.g., `https://hms-nu.vercel.app`) | Comma-separated if multiple |
| `BOOTSTRAP_ADMIN_PASSWORD` | `Admin@12345` or stronger | Remove after first login |
| `TIMEZONE` | `Asia/Kolkata` | For date calculations |

📝 **Optional Variables:**
- `HOSPITAL_NAME`: `Government District Hospital`
- `HOSPITAL_ADDRESS`: Your hospital address
- `HOSPITAL_PHONE`: Your phone number
- `ACCESS_TOKEN_EXPIRE_MINUTES`: `30` (default)
- `REFRESH_TOKEN_EXPIRE_DAYS`: `7` (default)

---

## Deployment Steps

### 1. Database Setup ✅
- [x] PostgreSQL database created in Render
- [x] Note the Internal Database URL

### 2. Backend Configuration ⏳
- [ ] Go to Render Dashboard → `hms-backend` → **Environment**
- [ ] Set `DATABASE_URL` to **Internal Database URL** (no trailing spaces!)
- [ ] Verify all required environment variables are set
- [ ] Click **Save Changes**
- [ ] Watch **Logs** tab for successful deployment

### 3. Verify Backend Deployment
- [ ] Visit `https://hms-backend-5fk4.onrender.com/api/health`
- [ ] Should return: `{"status":"ok","database":"ok"}`
- [ ] Visit `https://hms-backend-5fk4.onrender.com/docs` for API documentation

### 4. Frontend Configuration
- [ ] Ensure `frontend/vercel.json` has correct backend URL
- [ ] Current: `https://hms-backend-5fk4.onrender.com`
- [ ] Deploy to Vercel (auto-deploys on push to main)

### 5. Post-Deployment
- [ ] Test login with `admin` / `<BOOTSTRAP_ADMIN_PASSWORD>`
- [ ] Create staff accounts via User Management
- [ ] Remove `BOOTSTRAP_ADMIN_PASSWORD` from Render environment
- [ ] Update `CORS_ORIGINS` in backend to match actual Vercel URL

---

## Testing Checklist

### Backend Health Check
```bash
curl https://hms-backend-5fk4.onrender.com/api/health
# Expected: {"status":"ok","database":"ok"}
```

### Login Test
```bash
curl -X POST https://hms-backend-5fk4.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"Admin@12345"}'
# Expected: {"access_token":"...","token_type":"bearer","user":{...}}
```

### Frontend Test
1. Open your Vercel URL
2. Login with admin credentials
3. Check Dashboard loads
4. Try registering a test patient
5. Try adding a check-up

---

## Common Issues & Solutions

### ❌ Database connection failed
**Error**: `connection to server failed: FATAL: database "hms12 " does not exist`
**Solution**: Remove trailing whitespace from `DATABASE_URL` in Render environment

### ❌ CORS errors in browser
**Error**: `Access-Control-Allow-Origin` error
**Solution**: Update `CORS_ORIGINS` in Render to include your exact Vercel URL (with https://)

### ❌ 401 Unauthorized
**Error**: Cannot login
**Solution**: 
1. Check if migrations ran successfully in Render logs
2. Verify `BOOTSTRAP_ADMIN_PASSWORD` is set
3. Check if `SECRET_KEY` is set

### ❌ 500 Internal Server Error
**Error**: Backend returns 500
**Solution**: 
1. Check Render logs for detailed error
2. Verify all environment variables are set correctly
3. Ensure database is accessible

---

## Logs & Monitoring

### View Backend Logs
1. Render Dashboard → `hms-backend` → **Logs**
2. Look for:
   - Migration success: `Running upgrade -> <revision>`
   - Bootstrap admin: `Bootstrap admin: created 'admin' account`
   - Server start: `Uvicorn running on http://0.0.0.0:10000`

### View Database Logs
1. Render Dashboard → `hms12` → **Logs**
2. Monitor connections and queries

---

## Security Notes

⚠️ **Never commit these to Git:**
- `backend/.env` (contains local secrets)
- Database passwords
- `SECRET_KEY` values
- `BOOTSTRAP_ADMIN_PASSWORD`

✅ **Production Security:**
- Always use `COOKIE_SECURE=true` with HTTPS
- Use strong passwords (min 8 chars, mixed case, numbers)
- Remove `BOOTSTRAP_ADMIN_PASSWORD` after setup
- Regularly update dependencies
- Enable database backups in Render

---

## Useful Commands

### Generate Secret Key
```bash
python -c "import secrets; print(secrets.token_urlsafe(64))"
```

### Test Local Backend
```bash
cd backend
source .venv/bin/activate  # Windows: .venv\Scripts\activate
alembic upgrade head
python -m app.seed --bootstrap-admin
uvicorn app.main:app --reload --port 8000
```

### Test Local Frontend
```bash
cd frontend
npm install
npm run dev
# Opens at http://localhost:5173
```

---

## Support Resources

- **Render Documentation**: https://render.com/docs
- **Vercel Documentation**: https://vercel.com/docs
- **FastAPI Documentation**: https://fastapi.tiangolo.com
- **React Documentation**: https://react.dev

---

## Status

**Last Updated**: 2025-01-XX  
**Backend URL**: https://hms-backend-5fk4.onrender.com  
**Frontend URL**: (Add your Vercel URL here)  
**Database**: hms12 on Render PostgreSQL  
**Status**: 🔄 Configuration in progress
