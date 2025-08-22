# 🏢 RECONIQ - Professional Organization Setup Guide

## 🚀 Enhanced Features Overview

Your RECONIQ system now includes:

### ✅ **Organization-Based Authentication**
- Multi-organization support (Government, Law Enforcement, Education, Healthcare, etc.)
- Role-based access control (Admin, Operator, Viewer)
- Secure organization isolation

### ✅ **Comprehensive Person Registration**
- **50+ personal data fields** including:
  - Basic info (name, ID, documents)
  - Physical characteristics (height, weight, eye color, etc.)
  - Contact information (multiple addresses)
  - Emergency contacts
  - Professional/educational details
  - Security clearance levels
  - Medical information (optional)
  - Priority levels (Normal, High, Critical, VIP)

### ✅ **Universal CCTV Compatibility**
- Works with ALL CCTV camera brands
- RTSP stream support
- EZVIZ camera integration
- Generic IP camera support
- Real-time recognition with live database lookup

### ✅ **Professional UI/UX**
- Modern, clean interface
- Mobile-responsive design
- Organization branding
- Role-based navigation

## 📋 Installation & Setup

### **1. Database Migration (CRITICAL)**
```bash
cd C:/Users/pesak/Desktop/RECONIQ/facial_recognition_system

# Create new migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate
```

### **2. Create Super Organization (First Setup)**
```bash
python manage.py shell
```

```python
from identity_system.models import Organization, CustomUser
import uuid

# Create your organization
org = Organization.objects.create(
    name="Your Organization Name",
    organization_type="government",  # Change as needed
    registration_number="REG001",
    contact_person="Your Name",
    email="admin@yourorg.com",
    phone="+1234567890",
    address="Your Address",
    city="Your City",
    country="Your Country",
    license_key=str(uuid.uuid4()),
    is_active=True,
    max_users=50,
    max_people=10000
)

# Create admin user
admin = CustomUser.objects.create_user(
    username="admin",
    password="your_secure_password",
    email="admin@yourorg.com",
    first_name="Admin",
    last_name="User",
    organization=org,
    role="admin"
)

print(f"Organization created: {org.name}")
print(f"Admin user created: {admin.username}")
exit()
```

### **3. Start the Server**
```bash
python manage.py runserver
```

## 🔐 Access Credentials

- **Login URL**: http://127.0.0.1:8000/auth/login/
- **Username**: admin
- **Password**: your_secure_password

## 🎯 Organization Types Supported

1. **Government Agency** - Municipal, state, federal agencies
2. **Law Enforcement** - Police, FBI, security agencies  
3. **Educational Institution** - Schools, universities, colleges
4. **Healthcare Facility** - Hospitals, clinics, medical centers
5. **Corporate Organization** - Private companies, offices
6. **Security Company** - Private security firms
7. **Military/Defense** - Armed forces, defense contractors
8. **Border Control** - Immigration, customs, border patrol
9. **Other** - Custom organization types

## 👥 User Roles & Permissions

### **Administrator**
- ✅ Full system access
- ✅ Register/edit/delete people
- ✅ Manage users
- ✅ Access all dashboards
- ✅ View organization statistics
- ✅ CCTV monitoring

### **Operator**
- ✅ Register/edit people
- ✅ Access dashboards
- ✅ CCTV monitoring
- ✅ Search database
- ❌ Cannot manage users

### **Viewer**
- ✅ Search database
- ✅ View person details
- ✅ Basic statistics
- ❌ Cannot register people
- ❌ No CCTV access

## 📹 CCTV Integration Guide

### **Compatible Cameras**
- ✅ **EZVIZ** (Built-in integration)
- ✅ **Hikvision** (RTSP support)
- ✅ **Dahua** (RTSP support)
- ✅ **Axis** (RTSP support)
- ✅ **Any IP camera with RTSP**

### **RTSP Stream Format**
```
rtsp://username:password@camera_ip:port/stream_path
```

**Examples:**
- EZVIZ: `rtsp://admin:verification_code@192.168.1.100:554/h264/ch1/main/av_stream`
- Hikvision: `rtsp://admin:password@192.168.1.100:554/Streaming/Channels/101`
- Generic: `rtsp://user:pass@192.168.1.100:554/stream1`

## 🔧 Configuration Options

### **Organization Limits**
- **max_users**: Maximum number of users per organization
- **max_people**: Maximum number of people in database
- **license_key**: Unique organization identifier

### **Person Priority Levels**
- **Low**: General population
- **Normal**: Standard monitoring
- **High**: Important persons
- **Critical**: Wanted individuals
- **VIP**: Protected persons

### **Recognition Settings**
- **Confidence Threshold**: 0.3 - 0.9 (default: 0.6)
- **Recognition Interval**: 1-10 seconds
- **Face Detection**: Real-time processing

## 📊 Dashboard Features

### **Organization Dashboard**
- Real-time statistics
- User management
- Recent registrations
- Quick actions

### **CCTV Dashboard**
- Live video feeds
- Real-time recognition
- Face bounding boxes
- Recognition logs
- Alert system

### **Person Database**
- Comprehensive search
- Advanced filtering
- Recognition history
- Priority-based sorting

## 🚨 Security Features

### **Data Protection**
- Organization data isolation
- Encrypted face encodings
- Secure user authentication
- Role-based permissions

### **Audit Logging**
- Recognition events logged
- User activity tracking
- System access records
- Export capabilities

## 📱 Mobile Support

- ✅ Responsive design
- ✅ Mobile-friendly interface
- ✅ Touch-optimized controls
- ✅ Camera access from mobile devices

## 🔄 Database Integration

### **External Database Linking**
Your organization can integrate with existing databases:

1. **Government Systems** - Citizen databases, criminal records
2. **Educational Systems** - Student information systems
3. **Healthcare Systems** - Patient databases
4. **Corporate Systems** - Employee directories
5. **Law Enforcement** - Criminal databases, watchlists

### **API Endpoints Available**
- `/api/register/` - Register new person
- `/api/search/` - Search people
- `/api/cctv-recognize/` - Face recognition
- `/api/permissions/` - Check user permissions

## 🎨 UI Improvements

### **Professional Design**
- Modern gradient themes
- Consistent color scheme
- Professional typography
- Intuitive navigation

### **Enhanced UX**
- Form validation
- Loading states
- Interactive elements
- Keyboard shortcuts

## 📈 Performance Optimizations

### **Database Indexing**
- Fast searches by National ID
- Organization-based queries
- Priority level filtering

### **Image Processing**
- Optimized face encoding
- Compressed photo storage
- Fast recognition processing

## 🛠️ Troubleshooting

### **Common Issues**

**Authentication Error:**
```bash
# Reset admin password
python manage.py changepassword admin
```

**Database Issues:**
```bash
# Reset database
python manage.py migrate --fake-initial
python manage.py migrate
```

**Camera Connection:**
- Check network connectivity
- Verify RTSP credentials
- Test stream URL in VLC player

## 🔮 Advanced Features

### **Keyboard Shortcuts**
- `Ctrl + Space`: Start/stop recognition
- `Ctrl + S`: Capture frame
- `Ctrl + Shift + C`: Clear detections

### **Export Capabilities**
- Recognition logs (JSON)
- Person database (CSV)
- Session reports
- Audit trails

Your RECONIQ system is now a professional-grade facial recognition platform ready for organizational deployment! 🚀
