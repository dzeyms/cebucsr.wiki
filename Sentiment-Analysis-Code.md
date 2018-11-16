```
var d = new Date();
var utc = d.getTime() - (d.getTimezoneOffset() * 60000);
var nd = new Date(utc + (3600000*+8));

var year = nd.getFullYear();
var month = nd.getMonth()+1;
var day = nd.getDate();

var hour = nd.getHours();
var minute = nd.getMinutes();
var second = nd.getSeconds();

var newMsg = {
    payload: {
        tweet: msg.payload,
        score: msg.sentiment.score, year: year,
        month: month,
        day: day,
        hour: hour,
        minute: minute,
        second: second
    }
};

return newMsg;
```