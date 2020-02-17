- `not_authenticated`: User needs to log in to use this path/method combination.
  - Status code: `401 Unauthorized`
  - Body:
    ```
    {
      "error": "not_authenticated",
      "message": "you must log in to access this resource"
    }
    ```
- `not_authorized`: Authenticated user is not allowed to access the given resource.
  - Status code: `403 Forbidden`
  - Body:
    ```
    {
      "error": "not_authorized",
      "message": "you are not authorized to access this resource"
    }
    ```
- `rate_limited`: This client is being rate-limited.
  - Status code: `429 Too Many Requests`