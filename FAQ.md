Welcome to the FAQ section of the YTDL-Panel wiki.

<details>
<summary><h3>Valid URLs</h3></summary>
The function is_validURL (YTDL-Panel API) checks whether a given UTF-8 string is a valid URL based on the following criteria:

***
1. **Protocol Validation:**
* The URL must begin with either "http://" or "https://://" to be considered valid.

2. **Hostname or IP:**
* The function verifies the validity of the hostname or IP address part of the URL. It allows alphanumeric characters, hyphens, dots, underscores, tildes, percent signs, dollar signs, ampersands, single quotes, parentheses, plus signs, commas, semicolons, equals signs, colons, and slashes. The hostname or IP is mandatory for a valid URL.

3. **Port Validation:**
* If provided, the port number must follow a colon (":") and consist of digits only. It is an optional part of the URL.

4. **Path Validation:**
* The path portion of the URL follows the hostname or IP and must start with a forward slash ("/"). It allows alphanumeric characters, hyphens, dots, underscores, tildes, percent signs, dollar signs, ampersands, single quotes, parentheses, plus signs, commas, semicolons, equals signs, and colons.

5. **GET Query Validation:**
* If present, the GET query part of the URL follows a question mark ("?") and includes alphanumeric characters, hyphens, dots, underscores, tildes, percent signs, dollar signs, ampersands, single quotes, slashes, question marks, and equals signs.

6. **Anchor Validation:**
* If an anchor (fragment identifier) is present, it follows a hash symbol ("#") and includes alphanumeric characters, hyphens, dots, underscores, tildes, percent signs, dollar signs, ampersands, single quotes, slashes, colons, and question marks.

***

The function uses a regular expression pattern to validate each part of the URL against the specified criteria. If all the criteria are met, the function returns true, indicating that the URL is valid. If any part of the URL does not match the expected pattern, the function returns false.

Please note that while this function covers the mentioned criteria, URL validation can be more complex depending on specific use cases and requirements.
</details>