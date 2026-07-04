# Quick Start Guide - BSc Student Counselling Portal

## 5-Minute Setup

### 1. Access the Application
Open your browser and navigate to the application URL provided.

### 2. Explore the Dashboard
The home page shows:
- **Total Students**: Number of enrolled students
- **Branches**: Number of academic branches
- **Counselling Sessions**: Active counselling sessions
- Quick links to all features

## Main Features at a Glance

### 📊 Main Sheet (Editable)
**Location**: Click "Main Sheet" or "View All Students"

**What you can do**:
- ✏️ **Edit Any Cell**: Click "Edit" to modify student information
- 🔍 **Search**: Type name or enrollment number to find students
- 📋 **Sort**: Organize by name, enrollment, or semester
- 📥 **Import**: Bulk add students from Excel/CSV
- ➖ **Delete**: Remove students

**Columns Available**:
1. Enrollment Number (ID)
2. Name
3. Faculty Number
4. Email
5. Phone
6. Branch
7. Semester (1-6)
8. CGPA
9. VAC III (Vacancy/Course - Sem III)
10. VOC III (Vocational - Sem III)
11. VAC IV (Vacancy/Course - Sem IV)
12. VOC IV (Vocational - Sem IV)
13. Status (Active/Inactive/Graduated)

### 🏢 Branch-wise View
**Location**: Click "Branch-wise"

**What you can do**:
- Click branch name to expand/collapse
- View all students in each branch
- See same detailed information as main sheet
- Filter by branch automatically

### 📥 Import Data (Excel/CSV)
**Location**: Main Sheet → "Import Excel" button

**Step-by-step**:
1. Click "📋 Template" to download sample file
2. Fill your data in Excel/CSV using the template format
3. Click "Import Excel" button
4. Select your file
5. Click "Import" button
6. Wait for success message
7. Data automatically appears in the list

**Required Fields**:
- Enrollment Number (must be unique)
- Name
- Branch (must match existing: CS, MATH, PHY, CHEM, BIO)
- Semester (1-6)

**Optional Fields**:
- Email
- Phone
- Faculty Number
- CGPA
- VAC III, VOC III, VAC IV, VOC IV
- Status

### 📋 Add Individual Student
**Location**: Student Management → "Add New Student"

**Fields to fill**:
- Enrollment Number* (unique)
- Full Name*
- Email
- Phone
- Faculty Number
- Branch* (select from dropdown)
- Semester* (1-6)
- CGPA (0-10)
- VAC III, VOC III, VAC IV, VOC IV
- Status

**Tips**:
- Fields marked with * are required
- Enrollment number must be unique
- CGPA should be between 0-10
- All optional fields can be left blank

### 📥 Export Data
**Location**: Click "Export" or "Export Reports"

**Export Types**:
1. **Main Sheet**: All students in one
2. **Branch-wise**: Separate sections per branch
3. **Complete**: Main + Branch-wise combined

**File Formats**:
- **Excel (.xlsx)**: Best for data analysis and manipulation
- **PDF/HTML**: Best for printing and sharing

**Steps**:
1. Select export type (radio buttons)
2. Select file format
3. Click "Download"
4. File downloads automatically

## Common Tasks

### Editing a Student
1. Go to **Main Sheet**
2. Find the student row
3. Click **Edit** button
4. Change any fields directly
5. Click **Save** (green button) or **Cancel** (gray button)
6. ✅ Done! Changes saved immediately

### Adding Faculty/Course Information
1. Edit a student (see above)
2. Fill in:
   - **VAC III**: Vacancy code for Semester 3
   - **VOC III**: Vocational course for Semester 3
   - **VAC IV**: Vacancy code for Semester 4
   - **VOC IV**: Vocational course for Semester 4
3. Click Save

### Importing 20 Students at Once
1. Create Excel file with 20 students
2. Go to **Main Sheet**
3. Click **📥 Import Excel**
4. Select your file
5. Click **Import**
6. Wait 3-5 seconds
7. See success message: "Successfully imported 20 students"

### Finding Students in a Branch
1. Go to **Branch-wise**
2. Click the branch name (e.g., "Computer Science")
3. List expands to show all 20 CS students
4. Click again to collapse

### Printing Student List
1. Go to **Export**
2. Select "Main Sheet"
3. Select "PDF"
4. Download file
5. Open PDF and print
6. ✅ Professional printout ready!

## Data Structure Explained

### Branches (5 Pre-configured)
- **CS** - Computer Science
- **MATH** - Mathematics
- **PHY** - Physics
- **CHEM** - Chemistry
- **BIO** - Biology

### Student Status
- **Active**: Currently enrolled
- **Inactive**: On leave/temporary absence
- **Graduated**: Completed degree

### Semesters
- Values: 1, 2, 3, 4, 5, 6
- Each semester is 6 months

### CGPA
- Scale: 0.0 to 10.0
- Decimal allowed (e.g., 8.45)
- Typically calculated from semester marks

## Tips & Tricks

### Search Tips
- Search is real-time (no need to press Enter)
- Case-insensitive (search "rahul" or "RAHUL")
- Searches in both enrollment number and name

### Sorting Tips
- Sort by Name: Alphabetical A-Z
- Sort by Enrollment: Number-based sorting
- Sort by Semester: 1-6 ascending

### Import Tips
- **Download template first** - ensures correct format
- Dates not needed (auto-added)
- All text is trimmed (spaces removed)
- Errors shown with row numbers for easy fixing

### Export Tips
- **Excel format**: Best for further editing
- **PDF format**: Best for sharing/printing
- Branch-wise: Great for department-specific reports
- Main sheet: Great for institutional reports

## Troubleshooting

### Import Error: "Enrollment number already exists"
- **Fix**: Change the enrollment number in your file to be unique
- Check if student already exists in system

### Import Error: "Branch not found"
- **Fix**: Check branch name spelling exactly
- Use branch names: Computer Science, Mathematics, Physics, Chemistry, Biology
- Not: CS, MATH, etc. (use full names)

### Data doesn't appear after import
- Wait 5 seconds for page to refresh
- Reload the page (Ctrl+R or Cmd+R)
- Check import success message for details

### Can't find a student
- Try searching without special characters
- Check exact spelling
- Try searching by enrollment number instead of name

### Edit button not working
- Make sure you clicked "Edit" button (blue button)
- Not "Delete" button (red button)
- Changes only save after clicking "Save" button

## Next Steps

1. **Download template** for your data format
2. **Prepare your data** in the correct format
3. **Import bulk students** in one operation
4. **Edit and manage** student information
5. **Export reports** as needed
6. **Track counselling** sessions

## Getting Help

- **Hover over buttons** for tooltips
- **Download template** to see expected format
- **Check error messages** - they're descriptive
- **Refresh page** if something seems stuck

## Best Practices

✅ **DO**:
- Download template before importing
- Test with 5-10 students before bulk import
- Keep enrollment numbers unique
- Use consistent branch names
- Export regularly as backup
- Edit data directly in main sheet

❌ **DON'T**:
- Use special characters in enrollment number
- Leave required fields blank during import
- Misspell branch names
- Use duplicate enrollment numbers
- Delete important students without backup
- Edit while page is loading

---

**Ready to get started? Go to Main Sheet and click Import Excel!** 🚀
