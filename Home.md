Welcome to the yachosan-api wiki!


## メモ

### スケジュール作成

    $ curl -X POST -v http://yachosan-api.herokuapp.com/api/v1/schedules -H 'Content-Type: application/json' -d '{"scheduleName": "ハッカソン@北千住", "scheduleDescription": "ハッカソンとラーメン。", "proposedDates":["2014-09-27", "2014-10-04", "2014-10-11", "2014-10-18", "2014-10-25", "2014-11-01"]}' 

### スケジュール詳細の取得

    $ curl http://yachosan-api.herokuapp.com/api/v1/schedules/02a5bdbd-7441-448a-b9fd-97f58562563a

### スケジュール修正

    $ curl -X PUT -v http://yachosan-api.herokuapp.com/api/v1/schedules/02a5bdbd-7441-448a-b9fd-97f58562563a -H 'Content-Type: application/json' -d '{"scheduleName": "ハッカソン@北千住", "scheduleDescription": "Yachosanハッカソンと牛骨ラーメン。"}' 

### 参加表明

    $ curl -X POST -v  http://yachosan-api.herokuapp.com/api/v1/schedules/02a5bdbd-7441-448a-b9fd-97f58562563a/participants -H 'Content-Type: application/json' -d '{"nickname": "making", "comment": "Yachosan APIのドキュメントを書くのと、認証・認可周りちゃんとします。", "replies":{"2014-09-27": "MAYBE", "2014-10-04": "OK", "2014-10-11": "MAYBE", "2014-10-18": "NG", "2014-10-25": "OK", "2014-11-01": "OK", "2014-11-08": "MAYBE"}}'