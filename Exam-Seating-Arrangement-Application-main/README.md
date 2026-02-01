# Exam-Seating-Arrangement
A Flask web app for generating subject-wise, round-robin based exam seating arrangements with student search and admin upload features.

## How It Works

This application allows administrators to upload student and classroom data, select subjects for different departments, and generate seating arrangements for exams. The seating is assigned in a round-robin manner, alternating between subjects to ensure fairness.

### Features

- **Admin Login**: Secure login for administrators using predefined credentials.
- **Data Upload**: Upload CSV files for students and classrooms.
- **Subject Selection**: Choose subjects for each department (AIDS, CCE, CSE, ECE).
- **Seating Assignment**: Generates round-robin seating arrangements based on selected subjects.
- **Student Search**: Students can search for their assigned seat by roll number.
- **Download Results**: Download the assigned seats as a CSV file.

### Workflow

1. **Login**: Admin logs in with email `examseating@gmail.com` and password `examcell@rit`.
2. **Upload Data**: Upload `students.csv` (with columns: roll_no, name, dept) and `classrooms.csv` (with column: classroom_name).
3. **Select Subjects**: Choose one subject per department from the available options in `subject_data.csv`.
4. **Assign Seats**: The app assigns seats in classrooms (30 seats per room), alternating subjects in order: AIDS, CCE, CSE, ECE.
5. **Download**: Download the `assigned_seats.csv` file.
6. **Student Access**: Students can visit the site and search for their seat by roll number.

## How to Run

### Prerequisites

- Python 3.x
- Virtual environment (recommended)

### Installation

1. Clone or download the repository.
2. Create a virtual environment:
   ```
   python -m venv venv
   ```
3. Activate the virtual environment:
   - On Windows: `venv\Scripts\activate`
   - On macOS/Linux: `source venv/bin/activate`
4. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
   Note: `requirements.txt` includes `pandas`. If Flask is not included, install it separately: `pip install flask`

### Running the App

1. Ensure `subject_data.csv` is in the root directory (with columns: dept, subject_code, subject_name).
2. Run the application:
   ```
   python app.py
   ```
3. Open a web browser and go to `http://127.0.0.1:5000`.
4. The app will run in debug mode.

### File Structure

- `app.py`: Main Flask application.
- `requirements.txt`: Python dependencies.
- `templates/`: HTML templates.
- `static/`: CSS and static files.
- `uploads/`: Directory for uploaded and generated CSV files.
- `subject_data.csv`: Subject options for departments.
