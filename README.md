# Student Management AI Assistant

An AI-powered assistant that allows users to retrieve student information using natural-language queries.

Built with **ASP.NET Core Web API (C#)**, a **C# MCP Server**, and a **Python AI Agent**, this project demonstrates how an AI Agent, Model Context Protocol (MCP), and REST API work together to provide intelligent access to application data.

## 1. Project Overview

Instead of manually calling API endpoints or searching through records, users can simply ask questions such as:

- Show all students.
- Find student with ID 101.
- Show students from the CSE department.
- Find students from the third year.
- Display the email address of student 102.
- How many students are there?

The AI Agent understands the request, selects the appropriate MCP tool, retrieves student information through the REST API, and presents the result in a friendly format.

## 2. Project Objectives

- Develop an ASP.NET Core Web API with GET operations.
- Create an MCP Server using C#.
- Expose REST API functionality through MCP tools.
- Develop a Python AI Agent using the OpenAI Agents SDK.
- Connect the AI Agent to the MCP Server.
- Understand the complete AI Agent → MCP → REST API workflow.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Backend API | ASP.NET Core Web API |
| Programming Language | C# |
| MCP Server | C# MCP SDK |
| MCP Package | ModelContextProtocol |
| AI Agent | Python |
| AI Framework | OpenAI Agents SDK |
| Data Storage | In-memory C# List<Student> |
| API Testing | Swagger / Postman |
| MCP Testing | MCP Inspector |
| Version Control | Git and GitHub |

**Note:** No database is required in Version 1.0. Student records are stored in memory and reset whenever the API restarts.

## 4. System Architecture

```text
                   User
                     |
                     v
               Python AI Agent
                     |
                     v
                 MCP Client
                     |
                     v
                C# MCP Server
                     |
                     v
              HttpClient Request
                     |
                     v
            ASP.NET Core Web API
                     |
                     v
             GET /api/students
             GET /api/students/{id}
                     |
                     v
             In-Memory Student Data
```

### How It Works

1. The user submits a natural-language question to the AI Agent.
2. The AI Agent understands the request and discovers available MCP tools.
3. The MCP Client communicates with the MCP Server.
4. The MCP Server uses HttpClient to call the appropriate REST API endpoint.
5. The REST API retrieves student information from the in-memory list.
6. The API response travels back through the MCP Server to the AI Agent.
7. The AI Agent presents the result in natural language.

**Important:** The MCP Server never accesses student data directly. All student information is retrieved through the REST API.

## 5. Student Data Model

| Property | Data Type | Description |
|---|---|---|
| Id | int | Unique student ID |
| Name | string | Student name |
| Email | string | Student email address |
| Department | string | Student department |
| Year | int | Current academic year |
| Phone | string | Student phone number |

### Sample Student Records

| ID | Name | Email | Department | Year | Phone |
|---|---|---|---|---|---|
| 101 | Arun | arun@example.com | CSE | 3 | 9876543210 |
| 102 | Priya | priya@example.com | ECE | 2 | 9876543211 |
| 103 | Ravi | ravi@example.com | IT | 4 | 9876543212 |
| 104 | Karthik | karthik@example.com | CSE | 3 | 9876543213 |
| 105 | Divya | divya@example.com | ECE | 1 | 9876543214 |

*Phone numbers are dummy values for demonstration purposes.*

## 6. REST API Endpoints

Version 1.0 supports GET operations only.

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Retrieve all students |
| GET | `/api/students/{id}` | Retrieve a student by ID |

If a student does not exist, the API returns `404 Not Found`.

### Example Requests

```http
GET /api/students
GET /api/students/101
```

### Example JSON Response

```json
{
  "id": 101,
  "name": "Arun",
  "email": "arun@example.com",
  "department": "CSE",
  "year": 3,
  "phone": "9876543210"
}
```

## 7. MCP Server Tools

The MCP Server exposes the following tools:

| Tool Name | Input | Description |
|---|---|---|
| `get_students` | None | Retrieves all students through the REST API |
| `get_student_by_id` | id (int) | Retrieves one student using the student ID |

Both tools use HttpClient to communicate with the REST API.

The MCP Server handles API errors and returns meaningful error messages instead of crashing.

## 8. AI Agent Capabilities

The Python AI Agent is responsible for:

- Understanding natural-language questions.
- Identifying the required operation.
- Selecting the appropriate MCP tool.
- Executing the selected tool.
- Processing the returned student records.
- Generating friendly natural-language responses.

### Supported Queries

| User Query | Expected Action |
|---|---|
| Show all students | Calls `get_students` |
| Find student 101 | Calls `get_student_by_id` |
| Show student 102 details | Calls `get_student_by_id` |
| Find students from CSE | Retrieves all students and filters by department |
| Find third-year students | Retrieves all students and filters by year |
| How many students are there? | Retrieves all students and counts the records |

**Important Rule:** The AI Agent must retrieve real student information through MCP tools. It must never invent student records.

Department filtering, year filtering, and counting are performed by the AI Agent after retrieving all student records in Version 1.0.

## 9. Project Structure

```text
StudentManagementAI/
│
├── StudentManagement.API/
│   ├── Models/
│   │   └── Student.cs
│   ├── Controllers/
│   │   └── StudentsController.cs
│   ├── Services/
│   │   ├── IStudentService.cs
│   │   └── StudentService.cs
│   ├── Program.cs
│   └── appsettings.json
│
├── StudentManagement.MCP/
│   ├── Tools/
│   │   └── StudentTools.cs
│   ├── Services/
│   │   └── StudentApiService.cs
│   ├── Program.cs
│   └── appsettings.json
│
├── StudentManagement.Agent/
│   ├── agent.py
│   ├── requirements.txt
│   └── .env.example
│
├── docs/
│   └── architecture.md
│
├── .gitignore
└── README.md
```

## 10. Prerequisites

Install the following software before running the project:

- .NET SDK
- Python 3.10 or later
- Visual Studio Code or Visual Studio
- Git
- Node.js (for MCP Inspector)
- Postman (optional)
- OpenAI API key

## 11. Setup and Execution

### Step 1: Run the REST API

Open a terminal:

```bash
cd StudentManagement.API
dotnet run
```

Open the Swagger URL displayed in the terminal and test:

```http
GET /api/students
GET /api/students/101
```

Note the API base URL and port. The MCP Server uses this URL.

### Step 2: Configure the MCP Server

Configure the API base URL in:

`StudentManagement.MCP/appsettings.json`

Make sure it matches the running REST API address.

To test the MCP Server:

```bash
cd StudentManagement.MCP
dotnet run
```

Use MCP Inspector to inspect the registered tools:

```bash
npx @modelcontextprotocol/inspector dotnet run --project StudentManagement.MCP
```

### Step 3: Set Up the Python AI Agent

Open another terminal:

```bash
cd StudentManagement.Agent
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file from `.env.example` and configure:

```env
OPENAI_API_KEY=your_api_key_here
```

Never commit the `.env` file or expose your API key on GitHub.

Run the AI Agent:

```bash
python agent.py
```

Try asking:

```text
Show all students.
Find student 101.
Show all students from the CSE department.
How many students are there?
```

**Transport:** This project uses stdio for the Python Agent-to-MCP Server connection. The agent launches the MCP Server. The REST API must be running separately.

## 12. Application Workflow

1. Start the ASP.NET Core Web API.
2. The API exposes the student GET endpoints.
3. Start the Python AI Agent.
4. The agent launches and connects to the C# MCP Server through stdio.
5. The MCP Server registers its student tools.
6. The user submits a natural-language question.
7. The agent selects the correct MCP tool.
8. The MCP Server calls the REST API.
9. The REST API retrieves the requested student information.
10. The AI Agent displays the result.

## 13. Testing

| Test Case | Expected Result |
|---|---|
| GET all students | Returns all student records |
| GET student by valid ID | Returns the requested student |
| GET student by invalid ID | Returns 404 Not Found |
| Start MCP Server | Registers both MCP tools |
| Execute MCP tools | Retrieves data through the REST API |
| Ask agent to show all students | Displays all student records |
| Ask for CSE students | Displays matching students |
| Ask for student count | Returns the correct count |
| Ask for an invalid student | Reports that the student was not found |
| Stop REST API | Returns a meaningful error message |

## 14. Development Roadmap

- [ ] Create GitHub repository and project structure.
- [ ] Create the Student model and sample data.
- [ ] Implement GET student endpoints.
- [ ] Test the API using Swagger.
- [ ] Create the C# MCP Server.
- [ ] Register the student MCP tools.
- [ ] Connect the MCP Server to the REST API.
- [ ] Test MCP tools using MCP Inspector.
- [ ] Develop the Python AI Agent.
- [ ] Connect the AI Agent to the MCP Server.
- [ ] Test natural-language queries.
- [ ] Complete project documentation.

## 15. Future Enhancements

- Add student filtering endpoints.
- Add POST, PUT, and DELETE operations.
- Integrate PostgreSQL or SQL Server.
- Develop a React-based frontend.
- Implement authentication and authorization.
- Deploy the API and MCP Server.

## 16. Learning Outcomes

- REST API development using ASP.NET Core.
- C# programming fundamentals.
- HTTP GET operations and HttpClient integration.
- MCP Server creation and tool registration.
- Python AI Agent development.
- OpenAI Agents SDK integration.
- LLM-based tool selection.
- Communication between AI Agents and external services.

---

**Project Name:** Student Management AI Assistant

**Project Type:** AI Agent and MCP Integration

**Version:** 1.0 – Read-Only Student Information Retrieval

**Primary Objective:** Demonstrate how an AI Agent retrieves application data through an MCP Server connected to an ASP.NET Core REST API.