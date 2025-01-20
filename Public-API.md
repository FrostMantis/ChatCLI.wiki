# API Documentation

## Overview
- **Script Name**: ChatCLI
- **Description**: Briefly describe the purpose of your API.
- **Base URLS**: 
  - `https://fortbow.duckdns.org:5000/`
  - `wss://fortbow.duckdns.org:8765/`

## Authentication
- **Type**: [e.g., None, API Key, Bearer Token]
- **Instructions**: [PLANNED]

## Endpoints

### 1. [Endpoint Name]
- **URL**: `/endpoint/path`
- **Method**: [GET/POST/PUT/DELETE]
- **Description**: Briefly describe the functionality.

#### Request
- **Payload**:
  ```json
  {
    "key": "value"
  }
- **Query Parameters**:
  parameter: description

#### Response
- **Success (200 OK)**
  ```json
  {
    "key": "value"
  }

- **Error (4xx/5xx)**
  ```json
  {
    "error": "description"
  }

### 2. [Endpoint Name]
- **URL**: `/endpoint/path`
- **Method**: [GET/POST/PUT/DELETE]
- **Description**: Briefly describe the functionality.

#### Request
- **Payload**:
  ```json
  {
    "key": "value"
  }
- **Query Parameters**:
  parameter: description

#### Response
- **Success (200 OK)**
  ```json
  {
    "key": "value"
  }

- **Error (4xx/5xx)**
  ```json
  {
    "error": "description"
  }



## Error Codes
* 400: [Invalid information]
* 401: [Description]
* 404: [Endpoint not found]
* 500: [Server side error]