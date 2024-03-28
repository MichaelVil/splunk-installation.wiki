![image](https://github.com/MichaelVil/splunk-installation/assets/29435280/955d4e68-e86b-4a61-a24a-26d0a9d6804f)

```
<dashboard version="1.1">
  <label>Table Frame</label>
  <row depends="$alwaysHideCSS$">
    <panel>
      <html>
        <style>
        .dashboard-row .dashboard-panel {
          border: 2px black solid;
          border-spacing: 5px !important;
          border-top-left-radius: 15px;
          border-top-right-radius: 15px;
          border-bottom-right-radius: 15px;
          border-bottom-left-radius: 15px;
          }

        #table1 div [data-view="views/shared/results_table/ResultsTableMaster"]{
          overflow-y: auto !important;
          height: 300px !important;
        }
        #table1 div [data-view="views/shared/results_table/ResultsTableMaster"] table{
        border-collapse: collapse !important;
          width: 10px !important;
        }
        #table1 div [data-view="views/shared/results_table/ResultsTableMaster"] th {
          position: sticky !important;
          text-align: left !important;
          top: 0 !important;
        }
        </style>
      </html>
    </panel>
  </row>
  <row>
    <panel>
      <title>Table Frame</title>
      <table id="table1">
        <search>
          <query>index=_internal
| fields host source sourcetype
| stats values(*) as * by host source sourcetype</query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <sampleRatio>1</sampleRatio>
        </search>
        <option name="count">20</option>
        <option name="dataOverlayMode">none</option>
        <option name="drilldown">none</option>
        <option name="percentagesRow">false</option>
        <option name="rowNumbers">false</option>
        <option name="totalsRow">false</option>
        <option name="wrap">true</option>
      </table>
    </panel>
  </row>
</dashboard>
```