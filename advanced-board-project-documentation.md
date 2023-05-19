Project Documentation
Project Overview
This project is a web-based application that facilitates job search and application submission. It provides a platform for job seekers to browse job listings, submit job applications, and for employers to manage job applications. The project aims to streamline the job application process and enhance the overall user experience.

Technologies Used:

1-Backend Framework: Express.js
2-Database: MySQL
3-API Testing: Postman
********
Architecture
The project follows a client-server architecture, with a backend API serving as the server-side component. The backend is built using Express.js, a popular Node.js framework for building web applications. It communicates with a MySQL database to store and retrieve job listings, job applications, and other relevant data.


Installation and Setup
To set up the project locally, follow these steps:

Clone the project repository from GitHub.
Install the required dependencies using npm .
Set up a MySQL database and configure the connection settings in the project.
Start the server using the command npm start or nodemon app.js.
The server will run on a specified port (default is 3000) and can be accessed locally via http://localhost:3000.
Usage
this is the app.js code that contain the main page and server:
"""""""""""""""""""""""""
const express = require('express');
const app = express();
const port = 3000;

const api = require('./components/BoardJops/api.jops');

app.use(express.json());

app.use('/api', api);

const debugSQLQuery = (req, res, next) => {
  console.log('Generated SQL query:', req.sqlQuery);
  next();
};

app.use(debugSQLQuery);

app.listen(port, () => {
  console.log(`Server started on port ${port}`);
});

""""""""""""""""""""""""""

First, I divided the project into many files under component called job board, and the division was as follows in the picture
![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/348021aa-8ae8-4979-863b-094c443fa762)


The project provides a set of API endpoints that can be accessed using Postman or any HTTP client tool. Below are the available API endpoints:

Job Listings
GET /api/jobs: Get all job listings.
GET /api/jobs/:id: Get job listing by ID.
POST /api/jobs: Create a new job listing.
PUT /api/jobs/:id: Update an existing job listing.
DELETE /api/jobs/:id: Delete a job listing.
Job Applications
POST /api/apply/:jobId: Submit a job application by providing the job ID, resume, and cover letter as form-data.
job faviorat-->
put('/applications/:applicationId/favorite'

For detailed information about the request and response formats, please refer to the API documentation.

API Documentation
For detailed API documentation, please refer to the Postman collection shared with this project. The collection contains all the available API endpoints along with example requests and responses.

**Here is an example--> **
1- at first this is mysql phpMyAdmin database:
"""""""""""""

![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/81e20b86-664b-4daf-8366-6e2b6db9af03)

"""""""""""""

2-Alternatively, you can access the API documentation by importing the Postman collection and viewing the documentation within the Postman application **and here is an example :**
![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/54b9f312-92bc-4dc7-a420-0a1c4754ea52)
**2-here is other example**

![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/e707441f-b53e-4440-91ae-819d3953888d)
 
**3- third example**
![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/dc927afb-f683-47d9-a950-e5a2bb7c2156)

**4- forth example **
![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/09ef1771-780d-4c58-b68f-b9ff52ca2e5b)

**5-fifth example:**
![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/010caa02-300d-404a-be83-b847e29d0abf)
 
**6-example job application:**
![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/ed54fb1a-0920-4c18-b89c-496657e83190)

**7-seven:** 
![image](https://github.com/Yazan-Alsade/AdvancedProject/assets/125811304/94ea3511-63df-48dd-a53c-fb7ac1a9567c)



**Testing**
The project has been thoroughly tested to ensure its functionality and reliability. The testing process involved the following steps:

1-Unit Testing: The individual components and functions of the backend were tested using unit tests. These tests validate the expected behavior of each function and help identify any issues or bugs.
2-Integration Testing: The integration of different components, such as the API endpoints, database connectivity, and data flow, was tested to ensure seamless communication and proper functioning.
3-API Testing: The API endpoints were extensively tested using Postman. Test cases were designed to cover different scenarios and edge cases, including valid and invalid inputs, error handling, and authentication.
4-Error Handling: Error scenarios were deliberately created during testing to ensure proper error handling and response messages.


**there is the full api.js code :**

""""""""""""""""""""""""""""""""
const express = require('express');
const router = express.Router();
const service = require('./services.jops');
const connection = require('../dbConn/databse');


// Get all job listings
router.get('/jobs', (req, res) => {
  service.getAllJobListings((err, jobListings) => {
    if (err) {
      res.status(500).json({ error: 'Error retrieving job listings' });
    } else {
      res.status(200).json(jobListings);
    }
  });
});

// Get job listing by ID
router.get('/jobs/:id', (req, res) => {
  const id = req.params.id;

  service.getJobListingById(id, (err, jobListing) => {
    if (err) {
      res.status(500).json({ error: 'Error retrieving job listing' });
    } else if (!jobListing) {
      res.status(404).json({ error: 'Job listing not found' });
    } else {
      res.status(200).json(jobListing);
    }
  });
});

// Create a new job listing
router.post('/jobs', (req, res) => {
  const jobListing = req.body;

  service.createJobListing(jobListing, (err, id) => {
    if (err) {
      res.status(500).json({ error: 'Error creating job listing' });
    } else {
      res.status(201).json({ id: id });
    }
  });
});

// Update an existing job listing
router.put('/jobs/:id', (req, res) => {
  const id = req.params.id;
  const jobListing = req.body;

  service.updateJobListing(id, jobListing, (err, success) => {
    if (err) {
      res.status(500).json({ error: 'Error updating job listing' });
    } else if (!success) {
      res.status(404).json({ error: 'Job listing not found' });
    } else {
      res.status(200).json({ success: true });
    }
  });
});

// Delete a job listing
router.delete('/jobs/:id', (req, res) => {
  const id = req.params.id;

  service.deleteJobListing(id, (err, success) => {
    if (err) {
      res.status(500).json({ error: 'Error deleting job listing' });
    } else if (!success) {
      res.status(404).json({ error: 'Job listing not found' });
    } else {
      res.status(200).json({ success: true });
    }
  });
});

// Search for job listings
router.get("/jobs/search", async (req, res) => {
  const { title, location, salary } = req.query;

  try {
    const jobs = await service.searchJobs(title, location, salary);
    res.json(jobs);
  } catch (error) {
    console.error("Error searching for jobs:", error);
    res.status(500).json({ error: "An error occurred while searching for jobs" });
  }
});
  
  // Save job search
  router.post('/jobs/search/save', async (req, res) => {
    const { title, location, salary } = req.body;
  
    try {
      await service.saveJobSearch(title, location, salary);
      res.status(200).json({ message: 'Job search saved successfully' });
    } catch (error) {
      console.error(error);
      res.status(500).json({ error: 'Error saving job search' });
    }
  });

  // Apply for a job
router.post('/apply', (req, res) => {
  const { jobId, resume, coverLetter } = req.body;
  const jobApplication = {
    jobId,
    resume,
    coverLetter
  };

  service.applyForJob(jobApplication, (error) => {
    if (error === 'Job not found') {
      return res.status(404).json({ error: 'Job not found' });
    } else if (error) {
      return res.status(500).json({ error: 'Internal Server Error' });
    }

    return res.status(200).json({ message: 'Job application submitted successfully' });
  });
});
// Get a job application by ID
router.get('/job-applications/:id', (req, res) => {
  const { id } = req.params;

  service.getJobApplicationById(id, (error, jobApplication) => {
    if (error) {
      console.error('Error retrieving job application:', error);
      res.status(500).json({ error: 'Failed to retrieve job application' });
    } else if (!jobApplication) {
      res.status(404).json({ error: 'Job application not found' });
    } else {
      res.json(jobApplication);
    }
  });
});

// Update a job application
router.put('/job-applications/:id', (req, res) => {
  const { id } = req.params;
  const { jobId, resume, coverLetter } = req.body;
  const jobApplication = { jobId, resume, coverLetter };

  service.updateJobApplication(id, jobApplication, (error, success) => {
    if (error) {
      console.error('Error updating job application:', error);
      res.status(500).json({ error: 'Failed to update job application' });
    } else if (!success) {
      res.status(404).json({ error: 'Job application not found' });
    } else {
      res.json({ success: true });
    }
  });
});

// Delete a job application
router.delete('/job-applications/:id', (req, res) => {
  const { id } = req.params;

  service.deleteJobApplication(id, (error, success) => {
    if (error) {
      console.error('Error deleting job application:', error);
      res.status(500).json({ error: 'Failed to delete job application' });
    } else if (!success) {
      res.status(404).json({ error: 'Job application not found' });
    } else {
      res.json({ success: true });
    }
  });
});

// API Endpoint to Toggle Application as Favorite
router.put('/applications/:applicationId/favorite', (req, res) => {
  const { applicationId } = req.params;
  const { isFavorite } = req.body;

  const sql = 'UPDATE job_applications SET is_favorite = ? WHERE id = ?';
  const values = [isFavorite, applicationId];

  connection.query(sql, values, (err, result) => {
    if (err) {
      console.error('Error updating application favorite status:', err);
      res.status(500).json({ error: 'An error occurred while updating application favorite status' });
    } else {
      res.status(200).json({ message: 'Application favorite status updated successfully' });
    }
  });
});



  

module.exports = router;

"""""""""""""""""""""""""""""""" 
**There is an explaintion for this api :**

1. Get all job listings

Endpoint: GET /api/jobs
Description: Retrieves all job listings from the database.
Response: Returns an array of job listings.
2. Get job listing by ID

Endpoint: GET /api/jobs/:id
Description: Retrieves a specific job listing by its ID.
Parameters:
id: ID of the job listing
Response: Returns the job listing object if found, or an error message if not found.
3. Create a new job listing

Endpoint: POST /api/jobs
Description: Creates a new job listing.
Request Body: Job listing object containing the details of the job.
Response: Returns the ID of the created job listing.
4. Update an existing job listing

Endpoint: PUT /api/jobs/:id
Description: Updates an existing job listing.
Parameters:
id: ID of the job listing to update
Request Body: Updated job listing object.
Response: Returns a success message if the job listing was updated successfully, or an error message if not found or encountered an error.
5. Delete a job listing

Endpoint: DELETE /api/jobs/:id
Description: Deletes a specific job listing.
Parameters:
id: ID of the job listing to delete
Response: Returns a success message if the job listing was deleted successfully, or an error message if not found or encountered an error.
6. Search for job listings

Endpoint: GET /api/jobs/search
Description: Searches for job listings based on title, location, and salary.
Query Parameters:
title: (optional) Title of the job
location: (optional) Location of the job
salary: (optional) Salary of the job
Response: Returns an array of job listings that match the search criteria.
7. Save job search

Endpoint: POST /api/jobs/search/save
Description: Saves a job search with specified title, location, and salary.
Request Body:
title: Title of the job search
location: Location of the job search
salary: Salary of the job search
Response: Returns a success message if the job search was saved successfully, or an error message if encountered an error.
8. Apply for a job

Endpoint: POST /api/apply
Description: Submits a job application for a specific job.
Request Body:
jobId: ID of the job to apply for
resume: Resume of the applicant
coverLetter: Cover letter of the applicant
Response: Returns a success message if the job application was submitted successfully, or an error message if the job was not found or encountered an error.
9. Get a job application by ID

Endpoint: GET /api/job-applications/:id
Description: Retrieves a specific job application by its ID.
Parameters:
id: ID of the job application
Response: Returns the job application object if found, or an error message if not found.
10. Update a job application

Endpoint: PUT /api/job-applications/:id
Description: Updates an existing job application.
Parameters:
id: ID of the job application to update
Request Body: Updated job application object.
Response: Returns a success message if the job application was updated successfully, or an error message if not found or encountered an error.
11. Delete a job application

Endpoint: DELETE /api/job-applications/:id
Description: Deletes a specific job application.
Parameters:
id: ID of the job application to delete
Response: Returns a success message if the job application was deleted successfully, or an error message if not found or encountered an error.
12. Toggle Application as Favorite

Endpoint: PUT /api/applications/:applicationId/favorite
Description: Toggles the favorite status of an application.
Parameters:
applicationId: ID of the application to update
Request Body:
isFavorite: Boolean value indicating the favorite status
Response: Returns a success message if the application favorite status was updated successfully, or an error message if encountered an error.

**--->now this is the services.js file that contain all functions :**
const { v4: uuidv4 } = require('uuid');
const connection = require('../dbConn/databse');

// Get all job listings
function getAllJobListings(callback) {
  const sql = 'SELECT * FROM jobs';

  connection.query(sql, (err, results) => {
    if (err) {
      callback(err, null);
    } else {
      callback(null, results);
    }
  });
}

// Get job listing by ID
function getJobListingById(id, callback) {
  const sql = 'SELECT * FROM jobs WHERE id = ?';

  connection.query(sql, id, (err, results) => {
    if (err) {
      callback(err, null);
    } else if (results.length === 0) {
      callback(null, null);
    } else {
      callback(null, results[0]);
    }
  });
}

// Create a new job listing
function createJobListing(jobListing, callback) {
  const id = uuidv4();
  const { title, description, requirements, salary,location } = jobListing;
  const sql = 'INSERT INTO jobs ( id,title, description, requirements, salary,location) VALUES (?, ?, ?, ?, ?,?)';
  const values = [id, title, description, requirements, salary,location];

  connection.query(sql, values, (err) => {
    if (err) {
      callback(err);
    } else {
      callback(null, id);
    }
  });
}

// Update an existing job listing
function updateJobListing(id, jobListing, callback) {
  const { title, description, requirements, salary,location } = jobListing;
  const sql = 'UPDATE jobs SET title = ?, description = ?, requirements = ?, salary = ?,,location=? WHERE id = ?';
  const values = [title, description, requirements, salary,,location, id];

  connection.query(sql, values, (err, results) => {
    if (err) {
      callback(err);
    } else if (results.affectedRows === 0) {
      callback(null, false);
    } else {
      callback(null, true);
    }
  });
}

// Delete a job listing
function deleteJobListing(id, callback) {
  const sql = 'DELETE FROM jobs WHERE id = ?';

  connection.query(sql, id, (err, result) => {
    if (err) {
      callback(err);
    } else if (result.affectedRows === 0) {
      callback(null, false);
    } else {
      callback(null, true);
    }
  });
}

function searchJobs(title, location, salary) {
  return new Promise((resolve, reject) => {
    let query = "SELECT * FROM jobs WHERE 1=1";

    if (title) {
      query += ` AND title LIKE '%${title}%'`;
    }
    if (location) {
      query += ` AND location LIKE '%${location}%'`;
    }
    if (salary) {
      const [minSalary, maxSalary] = salary.split("-");
      query += ` AND salary BETWEEN ${minSalary} AND ${maxSalary}`;
    }

    connection.query(query, (error, results) => {
      if (error) {
        console.error("Error executing SQL query:", error);
        reject(error);
      } else {
        resolve(results);
      }
    });
  });
}

// Save job search for future reference
module.exports.saveJobSearch = async (title, location, salaryRange) => {
  const sql = 'INSERT INTO saved_searches (title, location, min_salary, max_salary) VALUES (?, ?, ?, ?)';
  const values = [title, location, salaryRange.min, salaryRange.max];

  return new Promise((resolve, reject) => {
    connection.query(sql, values, (error, results) => {
      if (error) {
        reject(error);
      } else {
        resolve(results.insertId);
      }
    });
  });
};
    
function applyForJob(jobApplication, callback) {
  const { jobId, resume, coverLetter } = jobApplication;

  // Check if the job exists
  const checkJobQuery = 'SELECT * FROM jobs WHERE id = ?';
  connection.query(checkJobQuery, jobId, (error, results) => {
    if (error) {
      callback(error);
    } else if (results.length === 0) {
      // Job not found
      callback('Job not found');
    } else {
      // Job found, insert the application
      const insertApplicationQuery = 'INSERT INTO job_applications (job_id, resume, coverLetter) VALUES (?, ?, ?)';
      const values = [jobId, resume, coverLetter];

      connection.query(insertApplicationQuery, values, (error) => {
        if (error) {
          callback(error);
        } else {
          callback(null);
        }
      });
    }
  });
}

  // Read a job application by ID
function getJobApplicationById(id, callback) {
  const sql = 'SELECT * FROM job_applications WHERE id = ?';

  connection.query(sql, id, (err, results) => {
    if (err) {
      callback(err, null);
    } else if (results.length === 0) {
      callback(null, null);
    } else {
      callback(null, results[0]);
    }
  });
}

// Update a job application
function updateJobApplication(id, jobApplication, callback) {
  const { jobId, resume, coverLetter } = jobApplication;
  const sql = 'UPDATE job_applications SET job_id = ?, resume = ?, coverLetter = ? WHERE id = ?';
  const values = [jobId, resume, coverLetter, id];

  connection.query(sql, values, (err, results) => {
    if (err) {
      callback(err);
    } else if (results.affectedRows === 0) {
      callback(null, false);
    } else {
      callback(null, true);
    }
  });
}

// Delete a job application
function deleteJobApplication(id, callback) {
  const sql = 'DELETE FROM job_applications WHERE id = ?';

  connection.query(sql, id, (err, result) => {
    if (err) {
      callback(err);
    } else if (result.affectedRows === 0) {
      callback(null, false);
    } else {
      callback(null, true);
    }
  });
}


  

module.exports = {
  getAllJobListings,
  getJobListingById,
  createJobListing,
  updateJobListing,
  deleteJobListing,
  searchJobs,
  applyForJob,
  getJobApplicationById,
  updateJobApplication,
  deleteJobApplication

};
--------------------------------------------
**-->This is the explantion for this functions **
1-getAllJobListings(callback): This function retrieves all job listings from the database. It executes a SQL query to select all rows from the "jobs" table. The results are passed to the provided callback function.

2-getJobListingById(id, callback): This function retrieves a specific job listing by its ID. It executes a SQL query with a WHERE clause to select the row with the matching ID from the "jobs" table. The result is passed to the callback function.

3-createJobListing(jobListing, callback): This function creates a new job listing in the database. It generates a unique ID using the uuidv4 function from the 'uuid' module. The job listing object is inserted into the "jobs" table using an SQL INSERT query. The ID of the created job listing is passed to the callback function.

4-updateJobListing(id, jobListing, callback): This function updates an existing job listing in the database. It executes an SQL UPDATE query with the provided ID and job listing details to modify the corresponding row in the "jobs" table. The callback function receives a boolean value indicating the success of the update operation.

5-deleteJobListing(id, callback): This function deletes a specific job listing from the database. It executes an SQL DELETE query with the provided ID to remove the corresponding row from the "jobs" table. The callback function receives a boolean value indicating the success of the delete operation.

6-searchJobs(title, location, salary): This function searches for job listings based on the provided title, location, and salary criteria. It constructs an SQL SELECT query with optional conditions based on the provided parameters. The query is executed, and the results are returned as a promise.

7-saveJobSearch(title, location, salaryRange): This function saves a job search for future reference. It executes an SQL INSERT query to insert the search criteria (title, location, salary range) into the "saved_searches" table. The ID of the inserted record is returned as a promise.

8-applyForJob(jobApplication, callback): This function allows a user to apply for a job. It checks if the job exists in the database, and if so, it inserts the job application details (job ID, resume, cover letter) into the "job_applications" table. The callback function is called with an error if any occurred.

9-getJobApplicationById(id, callback): This function retrieves a specific job application by its ID. It executes an SQL query with a WHERE clause to select the row with the matching ID from the "job_applications" table. The result is passed to the callback function.

10-updateJobApplication(id, jobApplication, callback): This function updates an existing job application. It executes an SQL UPDATE query with the provided ID and updated job application details to modify the corresponding row in the "job_applications" table. The callback function receives a boolean value indicating the success of the update operation.

11-deleteJobApplication(id, callback): This function deletes a specific job application from the database. It executes an SQL DELETE query with the provided ID to remove the corresponding row from the "job_applications" table. The callback function receives a boolean value indicating the success of the delete operation.

12-The architecture of this code follows a common pattern in Node.js applications. It exports a set of functions that interact with the database using the connection object from the ../dbConn/database module. The functions generally follow a similar structure:

**They receive input parameters (such as ID, job listing details, or search criteria) along with a callback function.**
**They construct SQL queries to perform the desired database operations.**
**They execute the queries using the connection.query method, passing the necessary values.**
**They handle any errors that may occur during the query execution and invoke the callback function accordingly, passing the results or error information.**
------------------------------------------------------
**This the dbconn.js file:**
"""""""""""""""""""""""""""
const mysql=require('mysql2');
const connection=mysql.createConnection({
    host:'localhost',
    database:'board',
    user:'root',
    password:'',
})

module.exports = connection;

"""""""""""""""""""""""""""
