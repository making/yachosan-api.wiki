Welcome to the yachosan-api wiki!


## メモ

### スケジュール作成

    $ curl -X POST -v http://yachosan-api.herokuapp.com/api/v1/schedules -H 'Content-Type: application/json' -d '{"scheduleName": "ハッカソン@北千住", "scheduleDescription": "ハッカソンとラーメン。", "proposedDates":["2014-09-27", "2014-10-04", "2014-10-11", "2014-10-18", "2014-10-25", "2014-11-01"]}' 

### スケジュール詳細の取得

    $ curl http://yachosan-api.herokuapp.com/api/v1/schedules/bfb4fcaf-4929-4021-b541-da737d1e319a

### スケジュール修正

    $ curl -X PUT -v http://yachosan-api.herokuapp.com/api/v1/schedules/bfb4fcaf-4929-4021-b541-da737d1e319a -H 'Content-Type: application/json' -d '{"scheduleName": "ハッカソン@北千住", "scheduleDescription": "Yachosanハッカソンと牛骨ラーメン。"}' 

### 参加表明

    $ curl -X POST -v  http://yachosan-api.herokuapp.com/api/v1/schedules/bfb4fcaf-4929-4021-b541-da737d1e319a/participants -H 'Content-Type: application/json' -d '{"nickname": "making", "comment": "Yachosan APIのドキュメントを書くのと、認証・認可周りちゃんとします。", "replies":{"2014-09-27": "MAYBE", "2014-10-04": "OK", "2014-10-11": "MAYBE", "2014-10-18": "NG", "2014-10-25": "OK", "2014-11-01": "OK"}}'