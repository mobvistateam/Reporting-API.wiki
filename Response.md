The returned data is in json format.    

1. Return failed, then status = 0，msg returns an error message.    
Example:{"status":0,"msg":"sign is not null"}    

2. Return success, then status = 1，msg returns report data message.    
Example:    

a) Offer Report data:    
```java
{"status":1,"msg":[{"offer":"tap4fun_Spartanwars_ru","impression":"74","click":"3","conversion":"0","ctr":"4.05%","cvr":"0.00%","bid_rate":"$0.00","payout":"$0.00","date":"20150117"}]}
```
Name reference：
```java
'offer' => 'campaign',
'impression'=> 'impression',
'click'=> 'click',
'conversion' => 'install',
'ctr'=> 'ctr',
'cvr'=> 'cvr',
'bid_rate' => 'cpi',
'payout'=> 'revenue',
'date'=> 'date',
```

b) Country Report data:    
```java
{"status":1,"msg":[{"country":"Afghanistan","impression":"2617","click":"88","conversion":"0","ecpm":"0.00","payout":"$0.00","date":"20150117"}]}
```
Name reference:    
```java
'country' => 'country',
'impression' => 'impression',
'click' => 'click',
'conversion' => 'install',
'ecpm' => 'ecpm',
'payout' => 'revenue',
'date' => 'date',
```

