
# KPA Backend API Assignment

## 1. Setup Instructions

1. **Clone the repository**


git clone https://github.com/Deepti479/KPA-assignment.git
cd kpa_backend

Create Virtual Environment
python -m venv venv
venv\Scripts\activate   # On Windows
# OR
source venv/bin/activate # On Mac/Linux

Install Dependencies
pip install -r requirements.txt

Setup PostgreSQL Database
Install PostgreSQL
Create a database, e.g., kpa_db
Update .env file with your DB credentials:
DATABASE_URL=postgresql+psycopg2://username:password@localhost:5432/kpa_db

Start FastAPI Server
uvicorn main:app --reload
API available at: http://127.0.0.1:8000
Swagger UI: http://127.0.0.1:8000/docs
### **Tech Stack**


 Tech Stack

- **Python 3.12**
- **FastAPI** (Backend Framework)
- **PostgreSQL** (Database)
- **SQLAlchemy + Pydantic** (ORM & Data Validation)
- **Uvicorn** (ASGI Server)
- **Flutter Web/Desktop** (Frontend)
- **Postman** (API Testing)

APIs Implemented

1. **POST /api/forms/bogie-checksheet**
   - Inserts bogie checksheet data into PostgreSQL
   - Example Request:
     ```json
     {
       "axleGuide": "Worn",
       "bogieFrameCondition": "Good",
       "bolster": "Good",
       "bolsterSuspensionBracket": "Cracked",
       "lowerSpringSeat": "Good"
     }
     ```

2. **GET /api/forms/wheel-specifications**
   - Fetches all wheel specifications from the database

How to Test

1. **Run Backend**: `uvicorn main:app --reload`
2. **Open Swagger**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
3. **Use Postman**:
   - Import `KPA_form_data.postman_collection.json`
   - Test endpoints `/api/forms/bogie-checksheet` and `/api/forms/wheel-specifications`
4. **Check PostgreSQL**:
   - Verify inserted data using `SELECT * FROM bogie_checksheet;`
5. **Run Frontend (Optional)**:
   - Update `ApiConstant.baseUrl` to your FastAPI URL
   - Run `flutter run -d chrome`
   - Submit form → verify DB
