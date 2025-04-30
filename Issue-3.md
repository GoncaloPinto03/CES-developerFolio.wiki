## Correct Medium Error Message Handling #708

### Issue

The issue being addressed is documented in GitHub ticket [issue #708](https://github.com/saadpasta/developerFolio/issues/708) for the `developerFolio` project. The core problem was that when the application failed to fetch data from Medium (e.g., due to an invalid username being configured or receiving a `403 Forbidden` response from the Medium API), the system threw an incorrect error message constant: `ERR.requestMediumFailed`.

### Requirements

This fix addresses a bug in the error handling logic within the data fetching part of the application. The primary requirement is **correctness and clarity in error reporting**.

*   **User Story:** As a developer setting up or maintaining the portfolio, if I provide an incorrect Medium username in my environment variables or if Medium blocks the request, I should receive a clear and accurate error message pointing specifically to a Medium configuration or request issue, so I can easily debug the problem (e.g., check my `.env` file for the correct Medium username).
*   **Functional Requirement:** The error thrown upon a failed Medium API request (due to invalid user, 403, etc.) must use the `ERR.requestFailedMedium` constant.

### Source Code Files

The implementation of this fix involved modifications to one existing file:
`fetch.js`
```javascript
fs = require("fs");
const https = require("https");
process = require("process");
require("dotenv").config();

const GITHUB_TOKEN = process.env.REACT_APP_GITHUB_TOKEN;
const GITHUB_USERNAME = process.env.GITHUB_USERNAME;
const USE_GITHUB_DATA = process.env.USE_GITHUB_DATA;
const MEDIUM_USERNAME = process.env.MEDIUM_USERNAME;

const ERR = {
  noUserName:
    "Github Username was found to be undefined. Please set all relevant environment variables.",
  requestFailed:
    "The request to GitHub didn't succeed. Check if GitHub token in your .env file is correct.",
  requestFailedMedium:
    "The request to Medium didn't succeed. Check if Medium username in your .env file is correct."
};
if (USE_GITHUB_DATA === "true") {
  if (GITHUB_USERNAME === undefined) {
    throw new Error(ERR.noUserName);
  }

  console.log(`Fetching profile data for ${GITHUB_USERNAME}`);
  var data = JSON.stringify({
    query: `
{
  user(login:"${GITHUB_USERNAME}") { 
    name
    bio
    avatarUrl
    location
    pinnedItems(first: 6, types: [REPOSITORY]) {
      totalCount
      edges {
          node {
            ... on Repository {
              name
              description
              forkCount
              stargazers {
                totalCount
              }
              url
              id
              diskUsage
              primaryLanguage {
                name
                color
              }
            }
          }
        }
      }
    }
}
`
  });
  const default_options = {
    hostname: "api.github.com",
    path: "/graphql",
    port: 443,
    method: "POST",
    headers: {
      Authorization: `Bearer ${GITHUB_TOKEN}`,
      "User-Agent": "Node"
    }
  };

  const req = https.request(default_options, res => {
    let data = "";

    console.log(`statusCode: ${res.statusCode}`);
    if (res.statusCode !== 200) {
      throw new Error(ERR.requestFailed);
    }

    res.on("data", d => {
      data += d;
    });
    res.on("end", () => {
      fs.writeFile("./public/profile.json", data, function (err) {
        if (err) return console.log(err);
        console.log("saved file to public/profile.json");
      });
    });
  });

  req.on("error", error => {
    throw error;
  });

  req.write(data);
  req.end();
}

if (MEDIUM_USERNAME !== undefined) {
  console.log(`Fetching Medium blogs data for ${MEDIUM_USERNAME}`);
  const options = {
    hostname: "api.rss2json.com",
    path: `/v1/api.json?rss_url=https://medium.com/feed/@${MEDIUM_USERNAME}`,
    port: 443,
    method: "GET"
  };

  const req = https.request(options, res => {
    let mediumData = "";

    console.log(`statusCode: ${res.statusCode}`);
    if (res.statusCode !== 200) {
      throw new Error(ERR.requestFailedMedium);
    }

    res.on("data", d => {
      mediumData += d;
    });
    res.on("end", () => {
      fs.writeFile("./public/blogs.json", mediumData, function (err) {
        if (err) return console.log(err);
        console.log("saved file to public/blogs.json");
      });
    });
  });

  req.on("error", error => {
    throw error;
  });

  req.end();
}
```


##### Files Modified:
*   `fetch.js`: Modified to use the correct error constant when throwing an error related to Medium request failures.

##### Files Created:
*   None.

### Design of the Fix

The fix is straightforward and involves correcting a single line of code. The existing error handling structure already included constants for different error scenarios. The issue was simply that the wrong constant was being referenced in the specific case of a Medium request failure. So I had to change the constant to the correct requestFailedMedium constant.

### Source Code Change

The fix involved modifying a single line in `/home/runner/work/portfolio/portfolio/fetch.js`.

##### Relevant `ERR` object which contains the constants:

```javascript
const ERR = {
  noUserName:
    "Github Username was found to be undefined. Please set all relevant environment variables.",
  requestFailed:
    "The request to GitHub didn't succeed. Check if GitHub token in your .env file is correct.",
  requestFailedMedium:
    "The request to Medium didn't succeed. Check if Medium username in your .env file is correct."
};
```

```javascript


##### Change in `fetch.js` (Line 111):

**Before Fix:**
```javascript
// /home/runner/work/portfolio/portfolio/fetch.js:111
throw new Error(ERR.requestMediumFailed);
```

**After Fix:**
```javascript
// /home/runner/work/portfolio/portfolio/fetch.js:111
throw new Error(ERR.requestFailedMedium);
```

### Submission of the Fix

This correction was implemented directly by addressing the identified line of code. The change ensures that developers encountering issues with Medium integration receive the appropriate error message, resulting quicker troubleshooting of environment variable configurations or potential API access problems. The issue was solved in this [pull request #773](https://github.com/saadpasta/developerFolio/pull/773)