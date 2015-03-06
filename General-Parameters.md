<table>
<tbody>
<tr><td><em><b>Parameter</b></em></td><td><em><b>Type</b></em></td><td><em><b>Required?</b></em></td><td><em><b>Description</b></em></td>
<tr><td>sign</td><td>varchar</td><td>Yes</td><td><b>Mandatory.</b> Uniquely identifies the publisher, which is a 32-bit encryption string.<br>$sign = md5(SEND_CAMPAIGN_CODE . $sdate . $edate);</td>
<tr><td>channel</td><td>int</td><td>Yes</td><td><b>Mandatory.</b> Means APP ID.<br><b>Example:</b> channel=20.</td>
<tr><td>datatype</td><td>int</td><td>No</td><td>Optional. Data type.<br>
If datatype = 0, return offer report;<br>
If datatype = 1, return country report;<br>
If datatype is null, return offer report data for default.<br>
<tr><td>sdate</td><td>varchar</td><td>No</td><td>Optional. The begin data.<br>
<b>Example:</b> 2014-08-21. If sdate is null, return yesterday for default.
<tr><td>edate</td><td>varchar</td><td>No</td><td>Optional. The end data.<br>
<b>Example:</b> 2014-08-21. If edate is null, return yesterday for default.
</tbody>
</table>

> **IMPORTANT:**     
1. API parameters are all case sensitive, in lower case, and in http get method.    
2. SEND_CAMPAIGN_CODE is unique, provided by Mobvista.    
3. The interval of sdate and edate cannot exceed 31 days.    
Example: sdate: 2015-01-01，edate: 2015-01-31

