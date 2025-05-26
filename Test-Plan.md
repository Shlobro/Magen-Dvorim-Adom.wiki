## Test Cases

| Test ID | Test description                          | Pre-Condition               | Test Steps                                                                                   | Test Data                     | Expected Results                                         | Actual Results | Pass / Fail |
|---------|-------------------------------------------|-----------------------------|----------------------------------------------------------------------------------------------|-------------------------------|---------------------------------------------------------|----------------|-------------|
| 1       | Access Website – valid URL                | Website is up and running   | 1. Open browser  
2. Enter valid site URL                                                                      | N/A                           | Homepage loads successfully                             |                |             |
| 2       | Access Website – invalid URL              | —                           | 1. Open browser  
2. Enter malformed/unknown URL                                                               | `http://bad.url`             | Browser error (“Site can’t be reached”)                |                |             |
| 3       | Access Website – empty URL                | —                           | 1. Open browser  
2. Leave address bar blank  
3. Press Enter                                                                            | (no input)                    | No navigation; stays on default/new-tab page           |                |             |
| 4       | Submitting an open report about bee swarm | User on “Report Swarm” page | 1. Click “Report Swarm”  
2. Click “Submit”                                                                         | (all fields empty)            | Submission fails: “Please fill in all required fields” |                |             |
| 5       | Register as a new volunteer               | User on “Volunteer Reg.”    | 1. Click “Register as Volunteer”  
2. Submit empty form                                                                      | (no input)                    | Registration fails: “Please fill in all required fields” |                |             |
| 6       | Filtering volunteers                      | Volunteers exist in system  | 1. Navigate to map  
2. Select filter = “Outside Israel”                                                   | Filter = “Outside Israel”     | No volunteers displayed                                 |                |             |
| 7       | Submitting volunteer reg. w/ random data  | On “Volunteer Reg.”         | 1. Enter random name & ID  
2. Submit form                                                                            | Random chars                  | Registration fails: “Invalid name or ID format”         |                |             |
| 8       | Submitting swarm report w/ random location| On “Report Swarm”           | 1. Enter random location  
2. Submit form                                                                            | Random chars                  | Submission fails: “Invalid location”                    |                |             |
| 9       | Filtering volunteer statistics by year    | Dashboard loaded            | 1. Go to “Statistics”  
2. Filter “Calls per Year” = 1500                                                     | Year = 1500                   | No data displayed                                       |                |             |
| 10      | Logout                                    | Authenticated page          | 1. Click “Logout” button                                                                  | N/A                           | Redirected to homepage without dashboard elements       |                |             |

