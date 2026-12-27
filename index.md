# Portfolio
---

## Introduction

<div style="text-align: justify">
<p>This portfolio uses simulated data created for a fictional AHB called Riverfall Approved Housing Body for the purpose of visualising the geographical distribution of housing estates and properties and to test various hypotheses. I used AI (Copilot) to generate synthetic property addresses, housing scheme placenames, longitude and latitude coordinates, arrears figures and other information.</p>
   
<p>Riverfall has 678 properties divided between 21 housing and apartment schemes and 31 one-off housing and apartment schemes. These properties are dispersed throughout the Dublin City Council area in an almost equal split between houses and apartments.</p>


<p>The CSV dataset for Riverfall's property schemes can be downloaded <a href="csv/Riverfall-AHB-Housing-Scheme-Data.csv">here</a>.</p>

<p>I used QGIS to create a map showing coordinates of Riverfall's housing schemes:</p>
</div>
<center><a href="images/DCCMap.png" target="_blank">
   <img src="images/DCCMap.png" alt="Dublin Map" width="500">
</a></center>
<p>Note: Click on the maps, or open them in a new tab, to enlarge.</p> <br>

---
## Tenancy Sustainment: Identifying Potentially Vulnerable Tenants in Arrears

<i>Key Skills: QGIS, Copilot, Excel</i>

<div style="text-align: justify">
<p>Rent arrears and tenant vulnerability can be closely connected. Riverfall's Tenancy Sustainment function supports tenants who are at risk of homelessness or tenancy breakdown.</p>

<p>For this project I am examining the correlation between the Pobal HP (Haase–Pratschke) Deprivation Index and our tenants' household arrears figures in order to identify potentially vulnerable tenants.</p>

<p>Riverfall's identification of vulnerable tenants is not data-driven as such, as we take a person-centred approach, relying on the discernment and judgement of our Tenancy Sustainment Officer. However data analysis can be helpful and illustrative in identifying patterns of vulnerability and highlighting areas to investigate.</p>
   
<p>Pobal was established in 1992 by the Irish Government to support communities and local agencies in their work to achieve social inclusion and support community development. The Pobal HP Deprivation Index (which can be downloaded as raw data <a href="https://www.pobal.ie/data-library/deprivation-index/">here</a>) uses data from Census 2022, analysing ten measures of an area’s levels of disadvantage including educational attainment and employment status.</p>

<p>I have imported Pobal's Deprivation Index map, which is available to download on <a href="https://data.pobal.ie/portal/apps/sites/#/pobal-maps">Pobal Maps</a>, into QGIS to create a data visualisation of where tenants in Riverfall's DCC housing schemes fall in relation to the index. Pobal's Deprivation Index divides DCC's boundaries into Electoral Divisions and uses a graduated scale from Affluent to Very Disadvantaged (Riverfall schemes are in green):</p></div>

<center><a href="images/Pobal-Depriv.png" target="_blank">
   <img src="images/Pobal-Depriv.png" alt="Dublin Map" width="500">
</a></center>

<br>Next we will cross-check the Index with tenant arrears to look for correlations.<br>

The CSV dataset for Riverfall's tenant arrears can be downloaded <a href="csv/Riverfall-AHB-Housing-Arrears-Data.csv">here</a>.

<p>Currently 149 properties (23%) are in arrears, with negative balances ranging from -0.04 to -1,853.26. 323 properties (50%) have a zero balance (0.00), while 175 properties (27%) are in credit, with credit balances of up to 337.63.</p>

In QGIS, I created a map layer of arrears data to combine with the map layer of the Pobal Deprivation Index for our DCC schemes:
<center><a href="images/Pobal-Arrears.png" target="_blank">
   <img src="images/Pobal-Arrears.png" alt="Dublin Map" width="500">
</a></center>

<p>At a glance, we can observe that some of Riverfall's tenants, living within Disadvantaged areas, are in high arrears.</p>
<p>We have map coordinates for all our property addresses, so we can look for patterns at a granular level. If we zoom in on our two schemes in Cherry Orchard, we can observe multiple tenants in high arrears, moderate arrears and low arrears:</p>
<center><a href="images/Cherry-Orchard-Schemes.png" target="_blank">
   <img src="images/Cherry-Orchard-Schemes.png" alt="Dublin Map" width="500">
</a></center><p></p>

<p>Similarly, if we look at our scheme in Drimnagh we can observe that multiple tenants are in arrears:</p>  
<center><a href="images/Drimnagh-Scheme.png" target="_blank">
   <img src="images/Drimnagh-Scheme.png" alt="Dublin Map" width="500">
</a></center><br>


---
## Water Quality and Safety Monitoring

<i>Key Skills: QGIS, Copilot, Excel</i>

<div style="text-align: justify">
<p>Using publicly available datasets from Uisce Éireann (Irish Water) and the Environmental Protection Agency (EPA), this project examines drinking water quality across Riverfall's schemes.</p>
   
<p>I downloaded a <a href="https://services2.arcgis.com/OqejhVam51LdtxGa/ArcGIS/rest/services/watersupplyzonesDWQ_DeptView/FeatureServer">map layer</a> of Uisce Eireann's five Dublin City water supply zones and imported it into QGIS. I then created separate map layers based on the <a href="https://eparesearch.epa.ie/safer/downloadCheck.jsp?isoID=20267&rID=72026&atID=2284147">EPA's 2025 drinking water monitoring statistics</a> which give median measurements for lead, iron, nitrates, E. coli and other potential water contaminants, of which there are 26 in total across the five zones.</p>
</div>

<p>The five DCC Water Supply Zones have different borders from the DCC Committee Area Boundaries featured in the maps we've been looking at above:</p>
<center><a href="images/DCC-WSZ.png" target="_blank">
   <img src="images/DCC-WSZ.png" alt="Dublin Map" width="500">
</a></center>

<p>I created this map layer from CSV data which uses a scale to measure Coliform bacteria exceedances in Irish drinking water samples:</p>
<center><a href="images/DCC-WSZ-Colif.png" target="_blank">
   <img src="images/DCC-WSZ-Colif.png" alt="Dublin Map" width="500">
</a></center>
<p>Samples out of 100 are used so an exceedance of 2 is a 2% exceedance rate.</p>

<p>I created this map layer which gives a scale of lead exceendances in Irish drinking water samples:</p>
<center><a href="images/DCC-WSZ-Lead-2.png" target="_blank">
   <img src="images/DCC-WSZ-Lead-2.png" alt="Dublin Map" width="500">
</a></center><p></p>

<p>We can observe that in DCC Zone 1 Ballymore the lead exceedance rate could be as high as 3% in some properties. This could be a useful indicator should Riverfall be considering purchasing older housing stock in this area. Riverfall's Asset Management team should examine older plumbing installations and lead service connections for possible water contamination as part of their Pre-Acquisition Risk Assessment.</p>

<p>I created a new map layer for DCC Zone 1 Ballymore only, where we can examine the correlation between several water contaminants measured in 2025:</p>



<p>Using Excel formulas to look for statistical correlations, I found that on one sampling date (23rd June 2025) there were elevated levels of turbidity (15.6 NTU), iron (1,302 µg/L) and colour (25 Hazen) found in DCC Water Supply Zone 1 Ballymore.

The three results in tandem suggest a potential water-quality event. Turbidity measures the cloudiness of water caused by suspended particles. The compliance limit is 4 NTU so 15.6 NTU is 3.9 times the limit. Elevated turbidity, iron and discolouration in combination can point to sediment or corrosion.

</p>

---
<center>© 2026 Aengus Cooke. Powered by Jekyll and the Minimal Theme.</center>
