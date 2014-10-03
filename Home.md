Welcome to the yachosan-api wiki!


## メモ

### スケジュール作成

    $ curl -X POST -v http://yachosan-api.herokuapp.com/api/v1/schedules -H 'Content-Type: application/json' -d '{"scheduleName": "ハッカソン@北千住", "scheduleDescription": "ハッカソンとラーメン。", "proposedDates":["2014-09-27", "2014-10-04", "2014-10-11", "2014-10-18", "2014-10-25", "2014-11-01"]}' 

### スケジュール詳細の取得

    $ curl http://yachosan-api.herokuapp.com/api/v1/schedules/02a5bdbd-7441-448a-b9fd-97f58562563a

### スケジュール修正

    $ curl -X PUT -v http://yachosan-api.herokuapp.com/api/v1/schedules/02a5bdbd-7441-448a-b9fd-97f58562563a -H 'Content-Type: application/json' -d '{"scheduleName": "ハッカソン@北千住", "scheduleDescription": "Yachosanハッカソンと牛骨ラーメン。（朱峰改）", "proposedDates": ["2014-10-04","2014-10-05","2014-10-11","2014-10-12","2014-10-13","2014-10-18","2014-10-19","2014-10-25","2014-10-26","2014-11-01","2014-11-02","2014-11-03","2014-11-08","2014-11-09"]}' 

### 参加表明

    $ curl -X POST -v  http://yachosan-api.herokuapp.com/api/v1/schedules/02a5bdbd-7441-448a-b9fd-97f58562563a/participants -H 'Content-Type: application/json' -d '{"nickname": "kjstylepp", "comment": "AngularJSでWebかスマホUIつくるでー", "replies":{"2014-10-04": "NG", "2014-10-05": "NG", "2014-10-11": "NG", "2014-10-12": "OK", "2014-10-13": "NG", "2014-10-18": "MAYBE", "2014-10-19": "NG", "2014-10-25": "NG", "2014-10-26": "NG", "2014-11-01": "NG", "2014-11-02": "OK", "2014-11-03": "OK", "2014-11-08": "OK", "2014-11-09": "OK"}}'


簡易クライアント

http://fiddle.jshell.net/fLLxyL1e/show/