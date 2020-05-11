
```js
function pastebinAdapter(apiOptions) {
  function buildParams(data) {
    return Object.keys(data).map(function(key) {
      return key + "=" + encodeURIComponent(data[key]);
    });
  }
  function request(url, data, callback) {
    var req = new XMLHttpRequest();
    req.open(data ? "POST" : "GET", "https://cors-anywhere.herokuapp.com/" + url);
    req.onreadystatechange = function(event) {
      var response = event.target;
      if (4 !== response.readyState) {
        return;
      }
      if (response.status < 200 || response.status >= 400) {
        callback(new Error("Could not send encrypted data to server"), "")
      } else {
        callback(undefined, response.responseText);
      }
    };
    if (data !== undefined) {
      req.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
      var postData = buildParams(data)
        .concat(buildParams(apiOptions))
        .join("&");
      req.send(postData);
    } else {
      req.send();
    }
    return req;
  }

  return {
    create: function(data, callback) {
      request("https://pastebin.com/api/api_post.php", {
        api_paste_code: JSON.stringify(data),
        api_option: "paste"
      }, function(error, paste) {
        callback(error, {
          mnemo: paste.replace("https://pastebin.com", "https://pastebin.com/raw")
        });
      });
    },
    get: function(url, callback) {
      request(url, undefined, function(error, response) {
        if (error) {
          callback(error);
        } else {
          request("https://pastebin.com/api/api_post.php", {
            api_option: "delete",
            api_paste_key: url.replace("https://pastebin.com/raw/", "")
          }, callback.bind(this, undefined, JSON.parse(response)));
        }
      });
    }
  };
}

window.api = pastebinAdapter({
  api_paste_private: 1, // unlisted
  api_paste_expire_date: "10M",
  api_dev_key: "{{site.env.PASTEBIN_API_DEV_KEY}}",
  api_user_key: "{{site.env.PASTEBIN_API_USER_KEY}}"
});

```