# api_proxy_server.js

const http = require('http');
const url = require('url');
const PORT = 3000;
const BASE_API_URL = 'jsonplaceholder.typicode.com';

function fetchUserData(userId, callback) {
  const apiUrl = `users/${userId}`;
  http.get(apiUrl, (response) => {
    let data = '';
    if (response.statusCode === 404) {
      return callback(null, { statusCode: 404 });
    }
    response.on('data', (chunk) => {
      data += chunk;
    });
    response.on('end', () => {
      try {
        const userData = JSON.parse(data);
        if (Object.keys(userData).length === 0) {
          return callback(null, { statusCode: 404 });
        }
        const formattedData = {
          id: userData.id,
          name: userData.name,
          username: userData.username,
          email: userData.email,
          city: userData.address?.city,
          company: userData.company?.name
        };
        callback(null, formattedData);
      } catch (error) {
        callback(error, null);
      }
    });
  }).on('error', (error) => {
    callback(error, null);
  });
}

function fetchPostData(postId, callback) {
  const apiUrl = `posts/${postId}`;
  http.get(apiUrl, (response) => {
    let data = '';
    if (response.statusCode === 404) {
      return callback(null, { statusCode: 404 });
    }
    response.on('data', (chunk) => {
      data += chunk;
    });
    response.on('end', () => {
      try {
        const postData = JSON.parse(data);
        if (Object.keys(postData).length === 0) {
          return callback(null, { statusCode: 404 });
        }
        const formattedData = {
          id: postData.id,
          userId: postData.userId,
          title: postData.title,
          body: postData.body
        };
        callback(null, formattedData);
      } catch (error) {
        callback(error, null);
      }
    });
  }).on('error', (error) => {
    callback(error, null);
  });
}

function fetchTodoData(todoId, callback) {
  const apiUrl = `todos/${todoId}`;
  http.get(apiUrl, (response) => {
    let data = '';
    if (response.statusCode === 404) {
      return callback(null, { statusCode: 404 });
    }
    response.on('data', (chunk) => {
      data += chunk;
    });
    response.on('end', () => {
      try {
        const todoData = JSON.parse(data);
        if (Object.keys(todoData).length === 0) {
          return callback(null, { statusCode: 404 });
        }
        const formattedData = {
          id: todoData.id,
          userId: todoData.userId,
          title: todoData.title,
          completed: todoData.completed
        };
        callback(null, formattedData);
      } catch (error) {
        callback(error, null);
      }
    });
  }).on('error', (error) => {
    callback(error, null);
  });
}

const AVAILABLE_ROUTES = [
  'GET /users?id={userId}',
  'GET /posts?id={postId}',
  'GET /todos?id={todoId}',
];

function sendResponse(res, statusCode, contentType, data) {
  res.writeHead(statusCode, {
    'Content-Type': contentType
  });
  res.end(data);
}

function sendJSONError(res, statusCode, message, routes = []) {
  const errorData = {
    status: 'error',
    code: statusCode,
    message: message,
  };
  if (routes.length > 0) {
    errorData.available_endpoints = routes;
  }
  sendResponse(res, statusCode, 'application/json', JSON.stringify(errorData, null, 2));
}

function handle400(res) {
  sendJSONError(res, 400, "Bad Request: Required 'id' query parameter is missing or invalid.");
}

function handle404(res, message = 'Not Found. Check the available endpoints.') {
  sendJSONError(res, 404, message, AVAILABLE_ROUTES);
}

function handle500(res, resourceName, error) {
  console.error(`500 Error during ${resourceName} fetch:`, error.message);
  sendJSONError(res, 500, `Internal Server Error: Failed to fetch data for ${resourceName}.`);
}

function requestHandler(req, res) {
  const parsedUrl = url.parse(req.url, true);
  const path = parsedUrl.pathname;
  const method = req.method;
  const query = parsedUrl.query;

  if (method !== 'GET') {
    return sendJSONError(res, 405, `Method Not Allowed: ${method}. Only GET is supported.`);
  }

  if (path === '/') {
    const welcomeHtml = `
      <!DOCTYPE html>
      <html lang="en">
      <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Node.js Proxy Server</title>
        <script src="https:                                
        <link href="https:                                                                                         
        <style>body { font-family: 'Inter', sans-serif; }</style>
      </head>
      <body class="bg-gray-50 p-6 sm:p-10">
        <div class="max-w-4xl mx-auto bg-white p-6 sm:p-10 rounded-xl shadow-2xl border-t-4 border-blue-600">
          <h1 class="text-3xl sm:text-4xl font-extrabold text-blue-800 mb-6 border-b-2 pb-3"> Multi-Resource API Proxy </h1>
          <p class="text-gray-600 mb-8"> This local server leverages the native Node.js <code class="bg-yellow-100 text-yellow-800 rounded px-1">http</code> module to proxy and format data from <code class="bg-yellow-100 text-yellow-800 rounded px-1">https:                              
          <h2 class="text-2xl font-semibold text-gray-800 mb-4">Available Endpoints (GET)</h2>
          <div class="space-y-4">
            ${AVAILABLE_ROUTES.map(route => {
              const parts = route.split('?');
              const path = parts[0];
              const param = parts[1];
              let exampleId = '';
              if (path === '/users') exampleId = '1';
              else if (path === '/posts') exampleId = '5';
              else if (path === '/todos') exampleId = '10';
              return `//cdn.tailwindcss.com"></script>
        <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
        <style>body { font-family: 'Inter', sans-serif; }</style>
      </head>
      <body class="bg-gray-50 p-6 sm:p-10">
        <div class="max-w-4xl mx-auto bg-white p-6 sm:p-10 rounded-xl shadow-2xl border-t-4 border-blue-600">
          <h1 class="text-3xl sm:text-4xl font-extrabold text-blue-800 mb-6 border-b-2 pb-3"> Multi-Resource API Proxy </h1>
          <p class="text-gray-600 mb-8"> This local server leverages the native Node.js <code class="bg-yellow-100 text-yellow-800 rounded px-1">http</code> module to proxy and format data from <code class="bg-yellow-100 text-yellow-800 rounded px-1">https://${BASE_API_URL}</code>. </p>
          <h2 class="text-2xl font-semibold text-gray-800 mb-4">Available Endpoints (GET)</h2>
          <div class="space-y-4">
            ${AVAILABLE_ROUTES.map(route => {
              const parts = route.split('?');
              const path = parts[0];
              const param = parts[1];
              let exampleId = '';
              if (path === '/users') exampleId = '1';
              else if (path === '/posts') exampleId = '5';
              else if (path === '/todos') exampleId = '10';
              return `
                <div class="p-4 bg-blue-50 rounded-lg shadow-sm border border-blue-200 transition duration-300 hover:shadow-md">
                  <p class="font-mono text-lg text-blue-700 font-bold mb-1"> GET <span class="text-gray-900">${path}</span>?${param.replace(/\{.*\}/, `{${exampleId}}`)} </p>
                  <p class="text-sm text-gray-500"> Fetches single ${path.substring(1).slice(0, -1)} resource by ID. </p>
                  <p class="mt-2 text-xs bg-white p-1 rounded-md inline-block border text-gray-700"> Example: <a href="${path}?id=${exampleId}" class="text-blue-500 hover:text-blue-700" target="_blank"> http://localhost:${PORT}${path}?id=${exampleId} </a> </p>
                </div>
              `;
            }).join('')}
          </div>
          <h2 class="text-2xl font-semibold text-gray-800 mt-8 mb-4">Error Status Codes</h2>
          <ul class="list-disc list-inside space-y-2 text-gray-600">
            <li><code class="text-red-600 font-bold">400 Bad Request</code>: Missing or invalid <code>id</code> parameter.</li>
            <li><code class="text-red-600 font-bold">404 Not Found</code>: Invalid proxy route, or resource not found on the external API.</li>
            <li><code class="text-red-600 font-bold">500 Internal Error</code>: Network failure or unexpected error during fetching/parsing.</li>
          </ul>
        </div>
      </body>
      </html>
    `;
    return sendResponse(res, 200, 'text/html', welcomeHtml);
  }

  const resourceMap = {
    '/users': fetchUserData,
    '/posts': fetchPostData,
    '/todos': fetchTodoData
  };

  if (resourceMap[path]) {
    const resourceName = path.substring(1);
    const id = query.id;
    if (!id || isNaN(parseInt(id))) {
      return handle400(res);
    }
    const fetchFunction = resourceMap[path];
    fetchFunction(id, (error, data) => {
      if (error) {
        return handle500(res, resourceName, error);
      }
      if (data && data.statusCode === 404) {
        return handle404(res, `Resource ID ${id} not found for /${resourceName}.`);
      }
      const responseData = {
        resource: resourceName,
        ...data
