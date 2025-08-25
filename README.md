# 📘 Tutorial: Making HTTP Calls with MATLAB

MATLAB includes functions for constructing and sending HTTP requests. This allows you to connect to REST APIs, download data, or send information to web services.

---

## 1. The Basics: A Simple GET Request

```matlab
% Simple GET request to fetch data
url = "https://api.github.com/repos/matlab-deep-learning/LLMs-with-MATLAB";
response = webread(url)
```

🔎 `webread` is the quickest way to call an HTTP endpoint. It automatically parses JSON responses into MATLAB structures.

---

## 2. Sending Parameters in a Request

```matlab
% Example: GET request with query parameters
url = "https://api.agify.io"; % Predicts age by first name
params = struct("name","Yann");

data = webread(url, params)
```

➡️ `webread(url, params)` automatically appends `?name=Yann` to the URL.

---

## 3. Custom Headers (e.g. API Keys)

Some APIs require authentication using headers.

```matlab
% Example with headers
url = "https://api.openai.com/v1/models";

% Create HTTP header with an API key
headers = matlab.net.http.HeaderField("Authorization", "Bearer YOUR_API_KEY");

% Create request
request = matlab.net.http.RequestMessage("GET", headers);

% Send request
response = send(request, url);

% Parse body
json = response.Body.Data;
disp(json)
```

⚠️ Replace `YOUR_API_KEY` with your real API key.

---

## 4. POST Requests with JSON Body

```matlab
% Example: POST request with JSON body
url = "https://jsonplaceholder.typicode.com/posts";

body = struct("title","foo","body","bar","userId",1);

options = weboptions("MediaType","application/json");

response = webwrite(url, body, options);

disp(response)
```

🔎 `webwrite` is the simplest way to send POST requests.

---

## 5. Using the Full `matlab.net.http` Workflow

For more control, use the HTTP classes with [`matlab.net.http`](https://www.mathworks.com/help/matlab/http.html):

```matlab
import matlab.net.*
import matlab.net.http.*

url = "https://jsonplaceholder.typicode.com/posts";

% JSON body
bodyData = struct("title","MATLAB","body","Hello Web","userId",2);

% Build request
header = HeaderField("Content-Type","application/json");
req = RequestMessage("POST", header, jsonencode(bodyData));

% Send
resp = req.send(url);

disp(resp.StatusCode)
disp(resp.Body.Data)
```

This gives you low-level access to request/response handling.

---

## 6. Handling Errors

```matlab
try
    data = webread("https://api.github.com/invalid-endpoint");
catch ME
    fprintf("HTTP error: %s\n", ME.message);
end
```

---

## 7. Practical Example: Download Weather Data (Open-Meteo API)

```matlab
url = "https://api.open-meteo.com/v1/forecast";
params = struct( ...
    "latitude",48.85, ...   % Paris
    "longitude",2.35, ...
    "hourly","temperature_2m");

data = webread(url, params);

plot(data.hourly.time, data.hourly.temperature_2m)
xlabel("Time")
ylabel("Temperature (°C)")
title("Hourly Temperature in Paris")
grid on
```

---

## ✅ Summary

* Use `webread` / `webwrite` for quick requests.
* Use `matlab.net.http.*` for full control (headers, methods, error handling).
* JSON is parsed into MATLAB structs automatically.
* APIs with authentication require custom headers.

