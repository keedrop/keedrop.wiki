```js
function jsonbin_io_adapter(apiOptions) {
  function request(method, path, data, callback) {
    var req = new XMLHttpRequest();
    req.open(method, "https://api.jsonbin.io/v3/b/" + path);
    req.setRequestHeader("X-Master-Key", apiOptions.key);
    req.setRequestHeader("Content-Type", "application/json");
    req.onreadystatechange = function() {
      if (4 === req.readyState) {
        if (req.status < 200 || req.status >= 400) {
          callback(new Error("Could not send encrypted data to server"), "")
        } else {
          callback(undefined, req.responseText);
        }
      }
    }
    req.send(data);
  }

  return {
    create: function(data, callback) {
      request("POST", "", JSON.stringify(data), function(error, response) {
        error ? callback(error) : callback(undefined, { mnemo: JSON.parse(response).metadata.id })
      });
    },
    get: function(url, callback) {
      request("GET", url, undefined, function(error, response) {
        if (error) {
          return callback("secretNotFound");
        }
        var json = JSON.parse(response).record;
        req = request("DELETE", url, undefined, function(error) {
          callback(error, json);
        });
      });
    }
  };
}

window.api = jsonbin_io_adapter({
  key: "{{site.env.JSONBIN_IO_API_KEY}}"
});
```