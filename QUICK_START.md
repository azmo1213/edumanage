# EduManage Quick Start Guide

## 🚀 Quick Setup (3 Steps)

### Step 1: Deploy Firestore Rules
```
1. Firebase Console → edumanage-c803c
2. Firestore Database → Rules tab
3. Delete all, paste from: firestore.rules file
4. Click "Publish"
```

### Step 2: Start Live Server
```
1. Open EduManage folder in VS Code
2. Right-click index.html
3. Select "Open with Live Server"
4. Opens at: http://localhost:5500
```

### Step 3: Seed Demo Data (explicitly), then Log In
> Demo passwords are not stored in this repository and a failed login no longer seeds anything.

In the browser console (with index.html open), supply demo passwords locally and run the seeder once:
```js
window.__DEMO_SEED_PASSWORDS__ = { admin: '<ADMIN_PASSWORD>', teacher: '<TEACHER_PASSWORD>', student: '<STUDENT_PASSWORD>' };
await SeedData.run();
```
Then log in with `student1@edumanage.com` and the password you supplied. If the demo accounts already exist
on your Firebase project, simply log in — no seeding step is needed.

---

## 📱 Test All 3 Roles

### 🎓 Student
- Email: `student1@edumanage.com` / Password: `<DEMO_PASSWORD>`
- See: GPA 3.72, Attendance 94%, 5 Courses, Schedule, Grades, Notifications

### 👨‍🏫 Teacher
- Email: `teacher@edumanage.com` / Password: `<DEMO_PASSWORD>`
- Do: View groups, mark attendance, enter grades

### 👨‍💼 Admin
- Email: `admin@edumanage.com` / Password: `<DEMO_PASSWORD>`
- See: All users, all courses, statistics

---

## 🔍 Check Browser Console (F12)
```
[SeedData] Starting comprehensive seeding...
[SeedData] Creating user: ...
[SeedData] Seeding complete. Success: 9 Failed: 0
[Auth] login success after seeding, role: talaba
```

---

## ✅ What Got Fixed

| Issue | Fix |
|-------|-----|
| Empty Firestore | Comprehensive seed-complete.js with all collections |
| Missing DB functions | Added getContract(), getAllUsers() |
| Role-based queries broken | Fixed getGrades() with studentId vs uid |
| Auth functions missing | Added async getAllUsers() |
| Firestore rules blocking writes | Updated rules with proper role access |
| Seeding wasn't working | Added auto-seed on first test account login |

---

## 📊 Firestore Collections Created

1. ✅ **users** (4 accounts)
2. ✅ **courses** (5 courses)
3. ✅ **schedule** (5 class times × 3 people)
4. ✅ **grades** (multiple grades per student)
5. ✅ **groups** (2 groups)
6. ✅ **attendance** (7 days per student)
7. ✅ **notifications** (3 per student)
8. ✅ **tasks** (3 per student)
9. ✅ **contracts** (1 per student)

---

## 💾 Files Modified

```
✏️  seed-complete.js (NEW) - Comprehensive seeding
✏️  index.html - Added script import
✏️  db.js - Added functions, fixed queries
✏️  auth.js - Added async getAllUsers()
✏️  firestore.rules - Updated security rules
```

---

## 🎯 Next: Test the Seeding Process

1. Hard refresh browser (Ctrl+F5)
2. If your project has no demo data yet, seed it from the console (see Step 3)
3. Enter: `student1@edumanage.com` and its password
4. Click **Kirish**
5. Dashboard should show student data ✅

---

## 🆘 If Login Still Fails

**Check 1**: Firestore rules deployed?
- Go to Firebase Console → Firestore → Rules
- Verify rules are there and published

**Check 2**: Browser console shows errors?
- F12 → Console tab
- Look for [SeedData] or [Auth] logs
- Screenshot error and check REPAIR_SUMMARY.md

**Check 3**: Need to clear cache?
- F12 → Application → Clear Storage
- Refresh page
- Try login again

---

## 📧 Test Accounts (created only by SeedData.run())

```
Admin         | admin@edumanage.com         | <DEMO_PASSWORD>
Teacher       | teacher@edumanage.com       | <DEMO_PASSWORD>
Student 1     | student1@edumanage.com      | <DEMO_PASSWORD>
Student 2     | student2@edumanage.com      | <DEMO_PASSWORD>
```

---

## ✨ Seeding Workflow

```
Admin action only: set window.__DEMO_SEED_PASSWORDS__ → SeedData.run() → Firestore filled
Login is independent: login never creates accounts and never triggers seeding.
```

---

## 📞 Key Files Documentation

**seed-complete.js**
- 9 collections worth of data
- Uses Firestore Client SDK
- Runs only when called explicitly (`SeedData.run()`); passwords come from `window.__DEMO_SEED_PASSWORDS__`
- See: testAccounts, courseData, run()

**db.js**
- MockDB.getGrades() - role-aware filtering
- MockDB.getContract() - gets student contract
- MockDB.getAllUsers() - all users list

**firestore.rules**
- Students: read own grades, contracts, tasks
- Teachers: manage grades, attendance, groups
- Admins: full access

---

## 🎉 Success Indicators

- ✅ Student dashboard shows GPA & attendance
- ✅ "Fanlar" tab shows 5 courses
- ✅ "Dars jadvali" shows schedule
- ✅ "Baholar" tab shows grades
- ✅ Notifications appear in bell icon
- ✅ Teacher can see groups
- ✅ Admin can see all users

**Everything working?** 🎊 Project is ready!
