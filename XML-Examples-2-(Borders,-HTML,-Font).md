
![image](https://github.com/MichaelVil/splunk-installation/assets/29435280/6cf1ce78-581b-40a0-89df-66bc9e18c01f)


XML

```
<dashboard>
  <label>XML example</label>
  <row depends="$hide$">
    <panel>
      <!--creates an HTML panel in order to create an inline style sheet-->
      <html>
				<style>
      //
					<!--this creates a solid line border on the top and sides of the element with the id=row1-->{}
          #row1.dashboard-row.dashboard-layout-rowcolumn-row {
              border: solid !important;
              border-bottom: none !important;}
      //
					<!--this creates a solid line border only on the sides of the element with the id=row2-->{}
          #row2.dashboard-row.dashboard-layout-rowcolumn-row {
              border: solid !important;
              border-top: none !important;
              border-bottom: none !important;}
      //
					<!--this creates a solid line border on the bottom and sides of the element with the id=row3-->{}
          #row3.dashboard-row.dashboard-layout-rowcolumn-row {
              border: solid !important;
              border-top: none !important;}
      //
					<!--this makes panel1 have a smaller width than the other panels in the row-->{}  
          #panel1 {
              width: 15% !important}
      //
					<!--this colors the label of the single value, changes the font size, and changes the font to Courier New for d=panel1-->{}
          #panel1 .under-label {
              fill: #236d9c !important;
              text-align: justify !important;
              font-size: 12px !important;
              font-family: Courier New !important;}
      //
					<!--this colors the label of the single value, changes the font size, and also makes it bold for id=panel2-->{}
          #panel2 .under-label {
              fill: #f8be33 !important;
              font-size: 16px !important;
              font-weight: bold !important;}
      //
					<!--this colors the label of the single value, changes the font size, and also makes it italic for id=panel3-->{}
          #panel3 .under-label {
              fill: orange !important;
              font-size: 20px !important;
              font-style: italic !important;}
      //
					<!--this makes panel4 have a larger width than the other panels in the row-->{}  
          #panel4 {
              width: 35% !important}
      //
					<!--this changes the label font size and creates a red shadow for id=panel4-->{}   
          #panel4 .under-label {
              font-size: 24px !important;
              text-shadow: 8px 11px red !important;}
      //
					<!--this colors the 3rd column of the gentimes table as well as aligns the text in the column, changes the font size, nd changes the font to Times New Roman-->{}
          #gentimes td:nth-child(3) {
              color: purple !importan;
              text-align: justify !important;
              font-size: 15px !important;
              font-family: Times New Roman !important;}
      //
					<!--this colors and aligns the second panel title in row4-->{}
          #row4 .dashboard-element-title {
              color: blue !important;
              text-align: center !important;}
      //
					<!--this colors the data labels in the chart (or charts if there happened to be more than one) in row4-->{}        
          #row4 g.highcharts-data-labels text {
              fill: red !important;}
        
				</style>
			</html>
    </panel>
  </row>
  <row id="row1">
    <panel id="panel1">
      <single>
        <search>
          <query>| makeresults 
| eval result=100</query>
          <earliest>$earliest$</earliest>
          <latest>$latest$</latest>
        </search>
        <option name="rangeColors">["0x006d9c","0xf8be34","0xf1813f","0xdc4e41"]</option>
        <option name="rangeValues">[100,200,300]</option>
        <option name="refresh.display">progressbar</option>
        <option name="underLabel">cool number</option>
        <option name="useColors">1</option>
      </single>
    </panel>
    <panel id="panel2">
      <single>
        <search>
          <query>| makeresults 
| eval result=200</query>
          <earliest>$earliest$</earliest>
          <latest>$latest$</latest>
        </search>
        <option name="rangeColors">["0x006d9c","0xf8be34","0xf1813f","0xdc4e41"]</option>
        <option name="rangeValues">[100,200,300]</option>
        <option name="underLabel">cooler number</option>
        <option name="useColors">1</option>
      </single>
    </panel>
    <panel id="panel3">
      <single>
        <search>
          <query>| makeresults 
| eval result=300</query>
          <earliest>$earliest$</earliest>
          <latest>$latest$</latest>
        </search>
        <option name="rangeColors">["0x006d9c","0xf8be34","0xf1813f","0xdc4e41"]</option>
        <option name="rangeValues">[100,200,300]</option>
        <option name="refresh.display">progressbar</option>
        <option name="underLabel">coolest number</option>
        <option name="useColors">1</option>
      </single>
    </panel>
    <panel id="panel4">
      <single>
        <search>
          <query>| makeresults 
| eval result=400</query>
          <earliest>$earliest$</earliest>
          <latest>$latest$</latest>
        </search>
        <option name="rangeColors">["0x006d9c","0xf8be34","0xf1813f","0xdc4e41"]</option>
        <option name="rangeValues">[100,200,300]</option>
        <option name="refresh.display">progressbar</option>
        <option name="underLabel">less cool number</option>
        <option name="useColors">1</option>
      </single>
    </panel>
  </row>
  <row id="row2">
    <panel>
      <table id="gentimes">
        <search>
          <query>| gentimes start=-20 
| table starttime starthuman endtime endhuman</query>
          <earliest>$earliest$</earliest>
          <latest>$latest$</latest>
        </search>
        <option name="count">10</option>
        <option name="drilldown">cell</option>
        <option name="refresh.display">progressbar</option>
      </table>
    </panel>
  </row>
  <row id="row3">
    <panel>
      <html>
				<!--this creates a header-->
				<h1>Definitions</h1>
				<style>
    //
					<!--Creates a left column that takes up 50% of the space-->{}
        #left_col {
           float:left;
           width:50%;
        }
    //
					<!--Creates a right column that takes up 50% of the space-->{}
        #right_col {
           float:right;
           width:50%;
         }
				</style>
				<!--create a table with two columns using the stylesheet above and insert an image into the last line-->
				<div id="left_col">
					<b>Never gonna give:</b> you up 
					<br/>
					<b>Never gonna let:</b> you down
					<br/>
					<b>Never gonna run:</b> around and desert you
				</div>
				<div id="right_col">
					<b>Never gonna make:</b> you cry
					<br/>
					<b>Never gonna say:</b> goodbye
					<br/>
					<b>Never gonna tell:</b> a lie and hurt you 
					<img src="https://purepng.com/public/uploads/medium/facebook-thumbs-up-arc.png" width="25" height="25"/>
				</div>
			</html>
    </panel>
  </row>
  <row id="row4">
    <panel>
      <title>Count of Cool Things</title>
      <chart>
        <title>Secondary Cool Title</title>
        <search>
          <query>| gentimes start=-15 
| eval random1=random() 
| eval _time=starttime 
| timechart values(random1)</query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.axisTitleX.visibility">collapsed</option>
        <option name="charting.axisTitleY.visibility">collapsed</option>
        <option name="charting.chart">line</option>
        <option name="charting.chart.showDataLabels">minmax</option>
        <option name="charting.drilldown">none</option>
        <option name="charting.legend.placement">none</option>
        <option name="refresh.display">progressbar</option>
      </chart>
    </panel>
  </row>
</dashboard>
```