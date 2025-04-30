#Issue 3

## Correct Medium Error Message Handling #708

### Issue

The issue being addressed is documented in GitHub ticket #708 for the `developerFolio` project. The core problem was that when the application failed to fetch data from Medium (e.g., due to an invalid username being configured or receiving a `403 Forbidden` response from the Medium API), the system threw an incorrect error message constant: `ERR.requestMediumFailed`.

**Original Bug Report:**
*   **Title:** `throw new Error(ERR.requestMediumFailed) #708 / #773`
*   **Reporter:** `gvatsal60`
*   **Description:** The application incorrectly throws `ERR.requestMediumFailed` when a Medium user isn't found or access is forbidden (HTTP 403).
*   **File/Line:** `/home/runner/work/portfolio/portfolio/fetch.js:111`
*   **Error:** `Error at ClientRequest.<anonymous> (/home/runner/work/portfolio/portfolio/fetch.js:111:13)`
*   **Expected Behavior:** The system should throw a specific error message indicating a failure related to the Medium request configuration, using the existing `ERR.requestFailedMedium` constant.
*   **Actual Behavior:** The system threw `ERR.requestMediumFailed`, which was not the defined constant for this specific scenario.

### Requirements

This fix addresses a bug in the error handling logic within the data fetching part of the application. The primary requirement is **correctness and clarity in error reporting**.

*   **User Story:** As a developer setting up or maintaining the portfolio, if I provide an incorrect Medium username in my environment variables or if Medium blocks the request, I should receive a clear and accurate error message pointing specifically to a Medium configuration or request issue, so I can easily debug the problem (e.g., check my `.env` file for the correct Medium username).
*   **Functional Requirement:** The error thrown upon a failed Medium API request (due to invalid user, 403, etc.) must use the `ERR.requestFailedMedium` constant.

### Source Code Files

The implementation of this fix involved modifications to one existing file:

##### Files Modified:
*   `fetch.js`: Modified to use the correct error constant when throwing an error related to Medium request failures.

##### Files Created:
*   None.

### Design of the Fix

The fix is straightforward and involves correcting a single line of code. The existing error handling structure already included constants for different error scenarios. The issue was simply that the wrong constant was being referenced in the specific case of a Medium request failure.

1.  **Identify the Error Location:** The stack trace pointed directly to `/home/runner/work/portfolio/portfolio/fetch.js:111`.
2.  **Identify the Incorrect Code:** The line `throw new Error(ERR.requestMediumFailed);` was found at the identified location.
3.  **Identify the Correct Constant:** The provided context showed the `ERR` object definition, which included the intended constant:
    ```javascript
    const ERR = {
      noUserName:
        "Github Username was found to be undefined. Please set all relevant environment variables.",
      requestFailed:
        "The request to GitHub didn't succeed. Check if GitHub token in your .env file is correct.",
      requestFailedMedium: // <-- The correct constant
        "The request to Medium didn't succeed. Check if Medium username in your .env file is correct."
    };
    ```
4.  **Implement the Correction:** Replace the incorrect constant (`ERR.requestMediumFailed`) with the correct one (`ERR.requestFailedMedium`).

### Source Code Change

The fix involved modifying a single line in `/home/runner/work/portfolio/portfolio/fetch.js`.

##### Relevant `ERR` object definition (for context):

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

This correction was implemented directly by addressing the identified line of code. The change ensures that developers encountering issues with Medium integration receive the appropriate error message, resulting quicker troubleshooting of environment variable configurations or potential API access problems. (https://github.com/saadpasta/developerFolio/pull/773)