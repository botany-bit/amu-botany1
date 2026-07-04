# BSc Student Counselling Portal

A comprehensive web application for managing BSc student counselling, records, and academic data with advanced features for data import, editing, and export in multiple formats.

## Features

### 1. **Dashboard Home**
- Overview of total students, branches, and counselling sessions
- Quick access to main features
- Statistics cards for key metrics

### 2. **Main Sheet**
- **Editable Table**: All rows and columns are fully editable inline
- **Import Excel/CSV**: Bulk import student data from Excel or CSV files
- **Search & Filter**: Real-time search by name or enrollment number
- **Sort Options**: Sort by name, enrollment number, or semester
- **Template Download**: Download Excel template for correct import format
- **Delete**: Remove students from the database

### 3. **Columns Available**
- **Enrollment Number**: Unique student identifier
- **Name**: Full name of the student
- **Email**: Student email address
- **Phone**: Contact number
- **Faculty Number**: Faculty/Staff ID
- **Branch**: Academic branch (CS, MATH, PHY, CHEM, BIO)
- **Semester**: Current semester (1-6)
- **CGPA**: Cumulative Grade Point Average
- **VAC III**: Vacancy/Course for Semester III
- **VOC III**: Vocational/Course for Semester III
- **VAC IV**: Vacancy/Course for Semester IV
- **VOC IV**: Vocational/Course for Semester IV
- **Status**: Active, Inactive, or Graduated

### 4. **Branch-wise View**
- Expandable sections for each branch
- View all students filtered by their branch
- Same comprehensive data columns as main sheet
- Organized by academic branch

### 5. **Student Management**
- Add new students with complete information
- View all students in a table
- Edit student details
- Delete students
- Form validation for required fields

### 6. **Data Import**
- **Supported Formats**: Excel (.xlsx, .xls) and CSV
- **Template**: Download provided template for correct structure
- **Validation**: Automatic validation of required fields
- **Branch Mapping**: Automatic assignment to branches based on name
- **Error Handling**: Detailed error messages for failed imports
- **Batch Import**: Import multiple students at once

### 7. **Data Export**
Three export options available:

#### Main Sheet Export
- All students in a single sheet
- Complete information for each student
- Excel (.xlsx) or HTML format

#### Branch-wise Export
- Separate sheets/sections for each branch
- Organized by academic branch
- Easy to analyze branch-specific data

#### Complete Report
- Includes both main sheet and branch-wise organization
- Comprehensive view of all data

**Export Formats**:
- **Excel (.xlsx)**: For data manipulation and analysis
- **PDF/HTML**: For printing and documentation

### 8. **Counselling Sessions**
- Track counselling sessions for each student
- Session date, topic, notes, and recommendations
- Follow-up date tracking
- Session status management

## Technical Stack

- **Frontend**: Next.js 16 (React 19) with TypeScript
- **Backend**: Next.js API Routes
- **Database**: PostgreSQL with Drizzle ORM
- **Styling**: Tailwind CSS 4
- **Export Libraries**: 
  - ExcelJS for Excel generation
  - PDFKit for PDF generation
- **Import Library**: XLSX for Excel/CSV parsing

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL database

### Installation

1. **Install dependencies**:
```bash
npm install
```

2. **Configure environment**:
Create `.env` file with:
```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/app_db
```

3. **Setup database**:
```bash
npx drizzle-kit push
```

4. **Run development server**:
```bash
npm run dev
```

5. **Access the application**:
Open [http://localhost:3000](http://localhost:3000) in your browser

## API Endpoints

### Students
- `GET /api/students` - List all students
- `GET /api/students?branchId=1` - Filter by branch
- `POST /api/students` - Create new student
- `PUT /api/students/[id]` - Update student
- `DELETE /api/students/[id]` - Delete student

### Branches
- `GET /api/branches` - List all branches
- `POST /api/branches` - Create new branch

### Counselling Sessions
- `GET /api/counselling` - List all sessions
- `GET /api/counselling?studentId=1` - Filter by student
- `POST /api/counselling` - Create new session

### Import/Export
- `POST /api/import/excel` - Import from Excel/CSV
- `POST /api/export/excel` - Export to Excel
- `POST /api/export/pdf` - Export as PDF/HTML

## Data Structure

### Student Record
```json
{
  "id": 1,
  "enrollmentNumber": "CS001",
  "name": "Rahul Kumar",
  "email": "rahul.kumar@university.edu",
  "phone": "9876543210",
  "facultyNumber": "F001",
  "branchId": 1,
  "semester": 4,
  "cgpa": "8.50",
  "vacIII": "A1",
  "vocIII": "B1",
  "vacIV": "A2",
  "vocIV": "B2",
  "status": "active",
  "createdAt": "2026-07-03T04:41:57.637Z",
  "updatedAt": "2026-07-03T04:41:57.637Z"
}
```

### Branch Record
```json
{
  "id": 1,
  "name": "Computer Science",
  "code": "CS",
  "description": "Bachelor of Science in Computer Science",
  "createdAt": "2026-07-03T04:41:57.637Z"
}
```

## Import File Format

### Required Columns
- Enrollment Number (unique)
- Name (required)
- Branch (must match existing branch name)
- Semester (numeric value 1-6)

### Optional Columns
- Email
- Phone
- Faculty Number
- CGPA
- VAC III
- VOC III
- VAC IV
- VOC IV
- Status

### Example Import File
```csv
Enrollment Number,Name,Email,Phone,Faculty Number,Branch,Semester,CGPA,VAC III,VOC III,VAC IV,VOC IV,Status
CS001,John Doe,john@university.edu,9876543210,F001,Computer Science,4,8.5,A1,B1,A2,B2,active
CS002,Jane Smith,jane@university.edu,9876543211,F002,Computer Science,3,8.7,C1,D1,C2,D2,active
MATH001,Bob Johnson,bob@university.edu,9876543212,F003,Mathematics,5,8.2,E1,F1,E2,F2,active
```

## Features Usage Guide

### Importing Student Data
1. Go to **Main Sheet** page
2. Click **📥 Import Excel** button
3. Click **📋 Template** to download the template
4. Fill the Excel/CSV file with student data
5. Select your file and click **Import**
6. View success message with import count

### Editing Student Data
1. On **Main Sheet**, find the student row
2. Click **Edit** button on the right
3. Modify fields directly in the row
4. Click **Save** to update or **Cancel** to discard
5. Student data updates immediately

### Exporting Data
1. Go to **Export Reports** page
2. Select export type:
   - **Main Sheet**: All students in one sheet
   - **Branch-wise**: Separate sheets per branch
   - **Complete Report**: Both views
3. Select file format:
   - **Excel**: For analysis and manipulation
   - **PDF**: For printing and sharing
4. Click **Download** button

### Branch-wise View
1. Go to **Branch-wise** page
2. Click on branch name to expand/collapse
3. View all students in that branch
4. Click again to collapse
5. Each branch shows complete student information

## Database Schema

### students table
- id: Primary key
- enrollmentNumber: Unique identifier
- name: Student name
- email: Email address
- phone: Contact number
- facultyNumber: Faculty ID
- branchId: Foreign key to branches
- semester: Academic semester
- cgpa: Grade point average
- vacIII: Semester III vacancy/course
- vocIII: Semester III vocational course
- vacIV: Semester IV vacancy/course
- vocIV: Semester IV vocational course
- status: Student status
- createdAt: Record creation timestamp
- updatedAt: Last update timestamp

### branches table
- id: Primary key
- name: Branch name
- code: Branch code
- description: Branch description
- createdAt: Record creation timestamp

### counsellingSessions table
- id: Primary key
- studentId: Foreign key to students
- counsellorName: Name of counsellor
- sessionDate: Date of session
- topic: Session topic
- notes: Session notes
- recommendations: Counsellor recommendations
- followUpDate: Next follow-up date
- status: Session status
- createdAt: Record creation timestamp
- updatedAt: Last update timestamp

## Building for Production

```bash
npm run build
npm start
```

## Available Branches (Pre-configured)

1. **Computer Science (CS)**
2. **Mathematics (MATH)**
3. **Physics (PHY)**
4. **Chemistry (CHEM)**
5. **Biology (BIO)**

## Error Handling

The application includes comprehensive error handling:
- Form validation errors
- Duplicate enrollment number detection
- Branch matching validation during import
- Missing required field errors
- File format validation
- Database operation errors

## Performance Features

- Inline editing without page reload
- Optimized database queries
- Efficient Excel generation
- Responsive design for all screen sizes
- Fast search and filtering
- Pagination support (with extension)

## Future Enhancements

- Student counselling history tracking
- Advanced filtering and analytics
- Role-based access control
- Bulk edit operations
- File upload progress tracking
- Email notifications
- Student performance analytics
- Custom report generation

## Support

For issues or feature requests, please contact the development team.

## License

Educational use only. All rights reserved.
