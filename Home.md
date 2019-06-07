CalenderViewの使い方の解説とか
今後、必要に応じてページを分けていきます

# public メソッド
用意されているメソッドは以下の通り
(CalendarViewの変数に対して実行できる処理)

<img width=500 src="https://gyazo.com/6b2d7d55bff9a4fae811068325d8e24d.png"/>

使うだろう updateCalendar と setOnDayLongClickListener だけ紹介する

## updateCalendar
CalenderViewに「何かがある日」を登録できる

[試しにやってみた部分](https://github.com/rild/android-task-calendar-sample/commit/2c49891c44ede385f0aa35b6ceab2b9e91d6c36c)

```
// 変数を宣言する
HashSet<Date> eventDays;


// eventDaysを初期化する
eventDays = new HashSet<Date>();

// eventDaysに日付を登録する
// new Date() とやるとプログラムを実行した日の Date型の値が作られる
eventDays.add(new Date());
calendarView.updateCalendar(eventDays);
```

1. DatePickerで year/month/day を取得
https://akira-watson.com/android/datepicker-timepicker.html

2. year/month/day から Date 型変数を取得
https://stackoverflow.com/questions/16499228/creating-java-date-object-from-year-month-day

3. eventDaysに Date 型変数を登録

で「カレンダーに日付を登録する」ができるはず

HashSet<Date> eventDays は SharedPreferences とかなんか保存できるものに save しないと保存はされない

## setOnDayLongClickListener
[もともと setEventHandler だったもの](https://github.com/rild/android-task-calendar-sample/commit/7be16827d7525e57c1b2672f776981f4d05c9215)

OnClickListener とか OnItemClickListener とか既存のものと形式を揃えた

```
calendarView.setOnDayLongClickListener(new CalendarView.OnDayLongClickListener() {
            @Override
            public void onDayLongClick(Date date) {
                // ここに長押しされた時の処理をかく
            }
        });
```