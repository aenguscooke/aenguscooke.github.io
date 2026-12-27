# Portfolio
---

## Introduction

<div style="text-align: justify">
<p>This portfolio uses simulated data created for a fictional AHB called Riverfall Approved Housing Body for the purpose of visualising the geographical distribution of housing estates and properties to test various hypotheses. I used AI (Copilot) to generate synthetic property addresses, housing scheme placenames, longitude and latitude coordinates, arrears figures and other information.</p>
   
<p>Riverfall has 678 properties divided between 21 housing and apartment schemes and 31 one-off housing and apartment schemes. These properties are dispersed throughout the Dublin City Council area in an almost equal split between houses and apartments. The CSV dataset for Riverfall's property schemes can be downloaded <a href="csv/Riverfall-AHB-Housing-Scheme-Data.csv">here</a>.</p>

<p>Note: Click on maps, or open them in a new tab, to see enlarged versions.</p> 

<p>I used QGIS to create a map showing coordinates of Riverfall's housing schemes:</p>
</div>
<center><a href="images/DCCMap.png" target="_blank">
   <img src="images/DCCMap.png" alt="Dublin Map" width="500">
</a></center><br>

---
## Tenancy Sustainment: Identifying Potentially Vulnerable Tenants in Arrears

<i>Key Skills: QGIS, Copilot, Excel</i>

<div style="text-align: justify">
<p>Rent arrears and tenant vulnerability can be closely connected. Riverfall's Tenancy Sustainment function supports tenants who are at risk of homelessness or tenancy breakdown.</p>

<p>For this project I am examining the correlation between the Pobal HP (Haase–Pratschke) Deprivation Index and our tenants' household arrears figures in order to identify potentially vulnerable tenants. Riverfall's identification of vulnerable tenants is not data-driven as such, as we take a person-centred approach, relying on the discernment and judgement of our Tenancy Sustainment Officer. However data analysis can be helpful and illustrative in identifying patterns of vulnerability and highlighting areas to investigate.</p>
   
<p>Pobal was established in 1992 by the Irish Government to support communities and local agencies in their work to achieve social inclusion and support community development. The Pobal HP Deprivation Index (which can be downloaded as raw data <a href="https://www.pobal.ie/data-library/deprivation-index/">here</a>) uses data from Census 2022, analysing ten measures of an area’s levels of disadvantage including educational attainment and employment status.</p>

<p>I have imported Pobal's Deprivation Index map, which is available to download on <a href="https://data.pobal.ie/portal/apps/sites/#/pobal-maps">Pobal Maps</a>, into QGIS to create a data visualisation of where tenants in Riverfall's DCC housing schemes fall in relation to the index. Pobal's Deprivation Index divides DCC's boundaries into Electoral Divisions and uses a graduated scale from Affluent to Very Disadvantaged (Riverfall schemes are in green):</p></div>

<center><a href="images/Pobal-Depriv.png" target="_blank">
   <img src="images/Pobal-Depriv.png" alt="Dublin Map" width="500">
</a></center>

<br>Next we will cross-check the Index with tenant arrears to look for correlations.<br>

The CSV dataset for Riverfall's tenant arrears can be downloaded <a href="csv/Riverfall-AHB-Housing-Arrears-Data.csv">here</a>. Currently 149 properties (23%) are in arrears, with negative balances ranging from -0.04 to -1,853.26. 323 properties (50%) have a zero balance (0.00), while 175 properties (27%) are in credit, with credit balances of up to 337.63.
<br>

In QGIS, I created a map layer of arrears data to combine with the map layer of the Pobal Deprivation Index for our DCC schemes:
<center><a href="images/Pobal-Arrears.png" target="_blank">
   <img src="images/Pobal-Arrears.png" alt="Dublin Map" width="500">
</a></center><br>

<p>At a glance, we can observe that some of Riverfall's tenants, living within Disadvantaged areas, are in high arrears.</p>
<p>We have map coordinates for all our property addresses, so we can look for patterns at a granular level. If we zoom in on our two schemes in Cherry Orchard, we can observe multiple tenants in high arrears, moderate arrears and low arrears:</p>
<center><a href="images/Cherry-Orchard-Schemes.png" target="_blank">
   <img src="images/Cherry-Orchard-Schemes.png" alt="Dublin Map" width="500">
</a></center><br>

<p>Similarly, if we look at our scheme in Drimnagh we can observe multiple tenants are in arrears:</p>  
<center><a href="images/Drimnagh-Scheme.png" target="_blank">
   <img src="images/Drimnagh-Scheme.png" alt="Dublin Map" width="500">
</a></center><br>


---
## Water Quality and Safety Monitoring

<i>Key Skills: QGIS, Copilot, Excel</i>

<div style="text-align: justify">
<p>Using publicly available datasets from Uisce Éireann (Irish Water) and the Environmental Protection Agency (EPA), it is possible to examine drinking water quality across Riverfall's schemes.</p>
   
<p>I downloaded a <a href="https://services2.arcgis.com/OqejhVam51LdtxGa/ArcGIS/rest/services/watersupplyzonesDWQ_DeptView/FeatureServer">map layer</a> of Uisce Eireann's five Dublin City water supply zones and imported it into QGIS. I then created separate map layers based on the <a href="https://eparesearch.epa.ie/safer/downloadCheck.jsp?isoID=20267&rID=72026&atID=2284147">EPA's 2025 drinking water monitoring statistics</a> which give median measurements for lead, iron, nitrates, E. coli and other potential pollutants, of which there are 26 in total.</p>
</div>

<p>The five DCC Water Supply Zones have different borders from the DCC Committee Area Boundaries featured in the maps we've been looking at above:</p>
<center><a href="images/DCC-WSZ.png" target="_blank">
   <img src="images/DCC-WSZ.png" alt="Dublin Map" width="500">
</a></center>
<br>

<p>This map layer I created from CSV data uses a scale to measure Coliform bacteria exceedances in Irish drinking water samples:</p>
<center><a href="images/DCC-WSZ-Colif.png" target="_blank">
   <img src="images/DCC-WSZ-Colif.png" alt="Dublin Map" width="500">
</a></center>
<p>Samples out of 100 are used so an exceedance of 2 is a 2% exceedance rate.</p>

<p>I created this map layer which gives a scale of lead exceendances in Irish drinking water samples:</p>
<center><a href="images/DCC-WSZ-Lead.png" target="_blank">
   <img src="images/DCC-WSZ-Lead.png" alt="Dublin Map" width="500">
</a></center><p></p>

<p>We can observe that in DCC Zone 1 Ballymore the lead exceedance rate could be as high as 3% in some properties. This could be a useful indicator should Riverfall be considering purchasing older housing stock in this area. Riverfall's Asset Management team should examine older plumbing installations and lead service connections for possible water contamination as part of their Pre-Acquisition Risk Assessment.</p>

---
## Multivariate risk analysis of larger schemes

_Key Skills: Copilot, Excel_

<div style="text-align: justify">
<p>Using <a href="csv/Riverfall-AHB-Five-Factor-Risk-Data.csv">simulated data</a>, I am cross-referencing five risk factors for Riverfall's 21 larger schemes in order to do a multivariate correlation analysis. Housing, Property and Compliance factors are viewed together to get a holistic picture of scheme dysfunction where it occurs. The five risk factors are: Maintenance costs,	Repeat repairs, Tenant complaints, Rent arrears, Outstanding compliance actions.</p>

<p>I am using negative (red) and positive (green) scoring based on the following criteria:

<ul>
<li>Maintenance costs: simulated annual maintenance cost ≥ €1,200 per unit.</li>
<li>Repeat repairs: simulated repeat-repair rate ≥ 12%.</li>
<li>Tenant complaints: simulated ≥ 15 complaints per 100 units.</li>
<li>Rent arrears: ≥ 25% of units have a balance classified as Low, Moderate or High arrears.</li>
<li>Outstanding compliance actions: simulated ≥ 3 overdue actions per scheme.</li></ul>
   </p>
</div>

<p>This table give the risk factor scores for Riverfall's larger schemes:</p>

<section class="riverfall-risk" style="font-family:Arial,sans-serif;font-size:13px;color:#203044;max-width:1050px"><h2 style="font-size:20px;margin:12px 0">Riverfall AHB · Five-factor risk matrix</h2><p style="font-size:12px;margin:8px 0"><span class="red" style="font-weight:bold;color:#b91c1c">▼</span> Risk present   <span class="green" style="font-weight:bold;color:#15803d">▲</span> Risk absent</p><div class="scroll" style="overflow-x:auto"><table style="width:100%;border-collapse:collapse;font-size:12px"><thead><tr><th style="background:#eaf0f5;border-bottom:2px solid #c9d4de;padding:6px;text-align:left">Housing scheme</th><th style="background:#eaf0f5;border-bottom:2px solid #c9d4de;padding:6px;text-align:center">Maintenance costs</th><th style="background:#eaf0f5;border-bottom:2px solid #c9d4de;padding:6px;text-align:center">Repeat repairs</th><th style="background:#eaf0f5;border-bottom:2px solid #c9d4de;padding:6px;text-align:center">Tenant complaints</th><th style="background:#eaf0f5;border-bottom:2px solid #c9d4de;padding:6px;text-align:center">Rent arrears</th><th style="background:#eaf0f5;border-bottom:2px solid #c9d4de;padding:6px;text-align:center">Outstanding compliance actions</th></tr></thead><tbody><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Ballygall Orchard</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Lagan Road Court</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Kimmage Green</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Phibsborough Place</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Beaumont Grove</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Canal Gate House</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Ferryman's Quay House</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Dockside Court</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Tidewater Row</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Tolka Quay Court</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Gallan Park</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Cherrywood Lawn</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Lansdale Crescent</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Mourne Court</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Poolbeg Gate Court</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Dodder Point Terrace</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Dodder Bank Cottages</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Seafield Mews</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td><td class="arrow red" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#b91c1c" title="Risk present">▼</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Strand Gate House</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:left">Blackhorse Gardens</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;background:#fafcfd;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr><tr><td style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:left">Rathgar Court</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td><td class="arrow green" style="padding:4px 6px;border-bottom:1px solid #e8edf2;text-align:center;font-size:17px;font-weight:bold;color:#15803d" title="Risk absent">▲</td></tr></tbody></table></div><p style="font-size:12px;color:#536578">Hypothetical exercise: 21 larger schemes. Arrears derived from supplied simulated balances; other risk data simulated. Thresholds: maintenance ≥ €1,200/unit; repeat repairs ≥ 12%; complaints ≥ 15/100 units; arrears ≥ 25% of tenancies; overdue compliance actions ≥ 3.</p></section>
<br>

---
### Alzheimers's Disease / Healthy Brain MRI Images Classification and WGAN Generation

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/ADNI-brain-MRI-alzheimer-WGAN-generation-and-classification)
[![Open PDF](https://img.shields.io/badge/PDF-View%20Slides%20PDF-red?logo=adobe-acrobat-reader)](https://www.slideshare.net/Giorgio469575/identification-of-alzheimers-disease-using-a-deep-learning-method-based-on-t1w-brain-mri-images)

_Key Skills: Python (Keras, OpenCV), Image Generation, Medical Imaging, Wasserstein GAN, Data Augmentation, Image Classification_

<div style="text-align: justify">
<b>Brain</b> T1-Weighted <b>MRI</b> Images <b>Classification</b> and <b>WGAN Generation</b> (<b>Alzheimer's</b> and Healthy patients) for the purpose of data augmentation. Implemented in TensorFlow, trained on ADNI dataset.
<br> <br>
This project focused on Alzheimer's Disease through three main objectives. Firstly, a dataset of axial 2D slices was created from 3D T1-weighted MRI brain images, integrating clinical, genetic, and biological sample data. Secondly, a <b>Custom Resnet-18</b> was trained to <b>classify</b> these images, distinguishing between healthy individuals and those with Alzheimer's. Lastly, different techniques for managing <b>class imbalance</b> were evaluated to improve the classifier's performance and reduce bias, including the training of a generative model (<b>Wasserstein GAN</b>) on Alzheimer's Disease and Healthy images for the purpose of <b>generative data augmentation</b>.
</div>
<br>
<center><img src="images/WGAN_MRI_Example.png"/></center>
<br>

---
## Machine Learning

### Credit Card Transactions Fraud Detection Using KNIME.

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/Knime_Classification_Credit-Card-Fraud-Decection)
[![KNIME Hub Workflow](https://img.shields.io/badge/KNIME-View%20on%20KNIME%20HUB-yellow?logo=Knime)](https://kni.me/w/c2_iSRBcc1v7b6pUn)
[![Project Report](https://img.shields.io/badge/PDF-Read%20Report%20PDF-red?logo=adobe-acrobat-reader&logoColor=white)](https://github.com/giocoal/Knime_Classification_Credit-Card-Fraud-Decection/blob/main/Project_Report.pdf)

_Key Skills: KNIME, Classification, Fraud Detection, Random Forest, Support Vector Machine, Naive Bayes, Logistic Regression_

<div style="text-align: justify">
The project consists in the application of <b>different classification models</b> to a dataset containing data relating to <b>credit card transactions</b> for the <b>detection of financial fraud</b>.
<br> <br>
One of the most critical processes in finance is the <b>detection of fraudulent credit card transactions</b>. 
In the first part of the project, we compared different techniques to counter the presence of <b>unbalanced classes</b> within the dataset. Then we <b>compared the performance</b> of some of the most widely used <b>classification algorithms</b> in this area. To determine the best method, we did not limit ourselves to the usual metrics but also took into account the costs to the financial institution related to any errors the model may make, a key aspect in this area.
</div>
<br>
<center><img src="images/MLKnime.png"/></center>
<br>

---
### <ins>Bachelor's Thesis</ins>: *"Cluster Analysis on the Results of Molecular Simulation of the Water Adsorption Process on Atmospheric Particulate Models"* <br> and <ins>Published Paper</ins>: *"Theoretical Investigation of Inorganic Particulate Matter: The Case of Water Adsorption on a NaCl Particle Model Studied Using Grand Canonical Monte Carlo Simulations"*

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.3390/inorganics11110421-6b3048?logo=google-scholar)](https://www.mdpi.com/2304-6740/11/11/421)
[![Poster DOI](https://img.shields.io/badge/Poster%20DOI-10.5281/zenodo.15850234-6b3048?logo=google-scholar)](https://zenodo.org/records/15850234)
[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/cluster-analysis-on-monte-carlo-simulations-of-water-adsorption-on-NaCl-atmospheric-particulate/tree/main)
[![Open PDF](https://img.shields.io/badge/PDF-Read%20Thesis%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/Cluster_analysis_Visualization_Computational_Chemistry/blob/223159ee1cbed45facdad444b1adbd9a03d60282/Tesi%20e%20presentazione/CarboneGiorgio_Tesi.pdf)
[![Open PDF](https://img.shields.io/badge/PDF-View%20Slides%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/cluster-analysis-on-monte-carlo-simulations-of-water-adsorption-on-NaCl-atmospheric-particulate/blob/main/thesis%20manuscript%20and%20presentation%20slides/Thesis_Presentation.pdf)


_Key Skills: Python (scikit-learn, scipy, matplotlib), Grand Canonical Monte Carlo Simulations, Clustering, DBSCAN_

<div style="text-align: justify">
During a <b>research internship</b> at the <b>Computational Physical Chemistry Laboratory</b> at the <b>University of Milano-Bicocca</b> i took part in a research project concerning the study, by means of <b>Monte Carlo computational simulations</b> in the Grand Canonical ensemble, of the <b>adsorption</b> process of <b>water</b> on model <b>surfaces of sodium chloride</b> (NaCl) atmospheric particulate matter of marine origin. <br>
My work involved performing a data analysis, and in particular a <b>cluster analysis</b> and <b>orientational analysis</b>, on the results of the 3-D molecular mechanics simulations, leveraging <b>unsupervised machine learning</b> (<b>DBSCAN</b>) for water <b>clusters detection</b>. <br>
I developed a script in Python language (NumPy, pandas, scikit-learn), capable of performing an automated (frame-by-frame) <b>data analysis of the configurations</b> (atomic coordinates of water molecules) generated during each simulation, conducted at a specific H2O pressure value. <br>
The results of the analysis provided a <b>molecular-level understanding</b> of the <b>aggregative phenomena</b> that characterise the adsorption process of water vapor on the NaCl surface. In particular, the script allows to: identify the number of clusters present in the system, classify them into 'islands' or 'layers' according to their shape and size, and study the orientation of water molecules moving away from the NaCl surface. <br>
The results of my study are collected in my <b>Bachelor's thesis</b>: <a href="https://github.com/giocoal/cluster-analysis-on-computational-chemistry-simulations-water-adsorption-on-atmosperic-particulate/blob/main/thesis%20manuscript%20and%20presentation%20slides/Thesis.pdf">"Cluster Analysis on the Results of Molecular Simulation of the Water Adsorption Process on Atmospheric Particulate Models."</a> <br>
Furthermore, during the course of the year 2023, I subsequently contributed, in the context of a voluntary collaboration with the corresponding authors' research groups, to the development of a <b>paper</b> entitled: <a href="https://www.mdpi.com/2304-6740/11/11/421">"Theoretical Investigation of Inorganic Particulate Matter: The Case of Water Adsorption on a NaCl Particle Model Studied Using Grand Canonical Monte Carlo Simulations."</a> (<a href="https://scholar.google.com/citations?user=yJfbN8AAAAAJ&hl=en&oi=sra">F. Rizza</a>, <a href="https://scholar.google.com/citations?user=F4g_VMYAAAAJ&hl=en&oi=sra">A. Rovaletti</a>, <a href="https://scholar.google.com/citations?user=C9pWqXAAAAAJ&hl=en&oi=sra">G. Carbone</a>, T. Miyake, <a href="url">C. Greco</a>, U. Cosentino), published on the international, peer-reviews and open access <a href="https://www.mdpi.com/journal/inorganics/about">Inorganics</a> journal by <a href="https://www.mdpi.com/">MDPI</a>, and a <b>poster contribution</b> presented at the <a href="https://sci2024.org/">XXVIII National Congress of Società Chimica Italiana (SCI2024)</a>. In particular, I was involved in the investigation, formal analysis and data curation phases. <br>

</div>
<br>
<center><img src="images/ComputationalChemistry1.png"/></center>
<br>

---
## Natural Language Processing

### Word Embedding (Word2Vec and CADE): the Evolution of Tópoi in the Italian Literary Tradition

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/word-embedding-italian-literature)
[![Open PDF](https://img.shields.io/badge/PDF-View%20Slides%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/word-embedding-italian-literature/blob/main/Project%20Report%20EN.pdf)

_Key Skills: Python (gensim, spaCy, NLTK, Word2Vec), Distibuctional Semantics, Literary Corpuses_

<div style="text-align: justify">
Using <b>distibuctional semantics</b> (<b>word2vec</b> family algorithms and the <b>CADE</b> framework) to learn <b>word embeddings</b> from the <b>Italian</b> literary corpuses we generated.
<br> <br>
The <b>goals</b> of our project were: 
<br>
<b>1.</b> to <b>obtain corpora</b> that were consistent with our research questions from a collection of texts obtained from two main sources; 
<br>
<b>2.</b> to use distibutional semantics, and in particular algorithms from the word2vec family, along with the CADE framework, in order to learn <b>word embeddings</b> from the generated and processed corpora;
<br>
<b>3.</b> and finally to <b>analyze</b> some particularly <b>long-lived tòpos</b>, chosen arbitrarily, to be able to answer some research questions.
</div>
<br>
<center><img src="images/DataSemanticsItalianLiterature.jpg"/></center>
<br>

---
### Extreme Text Summarization and Topic Modeling over Reddit Posts

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/reddit-tldr-summarizer-and-topic-modeling)
[![Open PDF](https://img.shields.io/badge/PDF-Read%20Report%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/reddit-tldr-summarizer-and-topic-modeling/blob/main/Paper/Paper%20-%20Text%20Summarization%20and%20Topic%20Modeling%20over%20Reddit%20Posts.pdf)
[![Open PDF](https://img.shields.io/badge/PDF-View%20Slides%20PDF-red?logo=adobe-acrobat-reader)](https://www.slideshare.net/Giorgio469575/extreme-extractive-text-summarization-and-topic-modeling-using-lsa-and-lda-techniques-over-reddit-posts)

_Key Skills: Python (gensim, spaCy, NLTK), Text Summarization, Topic Modeling, Latent Dirichlet Allocation, Latend Semantic Analysis_

<div style="text-align: justify">
<b>Extreme Extractive Text Summarization</b> and <b>Topic Modeling</b> (using <b>LSA and LDA</b> techniques) over Reddit Posts from <b>TLDRHQ dataset</b>.
<br> <br>
TL;DR, which is an acronym for ”Too Long; Didn’t Read” and is an extremely short summary of the post’s content that is good practice for Reddit users to leave at the end of a post. A system, such as a bot, capable to automatically generate the TL;DR of a post could improve Reddit usability. This project develops a supervised extractive summarization model to obtain TL;DR-like summaries, and uses LSA and LDA techniques for topic modeling analysis to identify hidden topics in posts
</div>
<br>
<center><img src="images/tldr.png"/></center>
<br>

---
## Time Series and Streaming Data 

### Electricity Consumption Forecasting Using Arima, UCM, Machine Learning (Random Forest and k-NN), and Deep Learning (GRU Recurrent Neural Network) Models

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/analysis-and-forecasting-tetouan-city-power-consumption-ARIMA-UCM-GRU)
[![Open PDF](https://img.shields.io/badge/PDF-View%20Report%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/analysis-and-forecasting-tetouan-city-power-consumption-ARIMA-UCM-GRU/blob/main/report/Project_Report.pdf)
[![Open Slides](https://img.shields.io/badge/PDF-View%20Slides%20PDF-red?logo=adobe-acrobat-reader)](https://www.slideshare.net/Giorgio469575/electricity-consumption-forecasting-using-arima-ucm-machine-learning-and-deep-learning-models)

_Key Skills: R (forecast, xts, ggplot2), Time Series Analysis, Time Series Forecasting, High-Frequency Time-Series, ARIMA, UCM, Python (Keras), GRU_

The <b>forecasting</b> of <b>time series</b> of <b>electricity consumption</b> plays an important role in efficient resource management and strategic planning in the energy sector. In this project, we analyse a <b>univariate, homogeneous, high-frequency time series</b> of electricity consumption measured every 10 minutes from 01/01/2017 to 30/11/2017, comparing <b>statistical (ARIMA and UCM)</b>, <b>Machine Learning (Random Forest and k-NN)</b> and <b>Deep Learning (GRU Recurrent Neural Network)</b> approaches to model the time series and forecast consumption for the month of December 2017. The best performing of the models in each family, trained on data sampled between 01/01/2017 to 31/10/2017 (or a portion thereof) and validated on November 2017 data, resulted in the following error measures: MAE(ARIMA)=1010.08, MAE(UCM)=1183.40 and MAE(ML)= 1184.07, leading the ARIMA approach to be the most accurate in forecasting among those tested.

<p align="center">
<img src="images/Validation.png" width="100%" />
<em>Forecasts for the validation set (November 2017) made with the best models for each class.</em>
</p>

### Restaurant's Revenue Loss During First COVID-19 Pandemic Lockdown

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/restaurant-revenue-loss-COVID-retrospective-analysis)
[![Open PDF](https://img.shields.io/badge/PDF-View%20Report%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/restaurant-revenue-loss-COVID-retrospective-analysis/blob/main/Project%20Report.pdf)

_Key Skills: R (forecast, xts, ggplot2), Time Series Analysis, ARIMA, UCM, Random Forest_

<div style="text-align: justify">
<b> Time Series </b> Analysis and <b> Forecasting </b> (using <b> ARIMA </b>, <b> UCM </b> and <b> Random Forest </b> models) of a <b> restaurant's revenue </b> during the first lockdown of the COVID-19 pandemic in Italy, to estimate the loss incurred..
<br> <br>
In this project we analyze the sales performance of six restaurants in Lombardy and Emilia-Romagna from 2018 to 2022. The study aims to identify patterns in the time series, estimate losses during the COVID-19 pandemic, and predict future restaurant trends, uses different models, including ARIMA and SARIMA, UCM, and Random Forest.
</div>
<br>
<center><img src="images/data-lab.png"/></center>
<br>

---
## Data Visualization

### Air Quality Evolution in the Milan Agglomeration: Data Analysis and Interactive Visualization

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/Air_Pollution_Data_Visualization_Tableau)
[![View on Tableau](https://img.shields.io/badge/Tableau-View_on_Tableau-orange?logo=Tableau)](https://public.tableau.com/app/profile/giorgio.carbone3907/viz/IndicediQualitdellAriaIQAnellagglomeratodiMilanoanalisidellandamentostagionaleeannualeCarboneCavallaroMarconziniScuri/Dashboard_HOME)
[![Open PDF](https://img.shields.io/badge/PDF-View%20Slides%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/Air_Pollution_Data_Visualization_Tableau/blob/main/Report/CarboneCavallaroMarconziniScuri.pdf)

_Key Skills: Tableau, Interactive Visualization, Air Quality Data Analysis_

<div style="text-align: justify">Has <b>air quality</b> improved over the past 15 years in and around <b>Milan</b>? Is the concentration of pollutants higher in winter or summer? and why? What are the main pollutants, and what meteorological and anthropogenic factors influence the seasonal pattern of their concentrations?
<br>
We tried to answer these, and other, questions by analyzing data from ARPA Lombardy. The results of our analysis were then displayed in an <b>interactive infographic</b> created using the <b>Tableau</b> platform.
</div>
<br>
<center><img src="images/ARPAVIZ.gif"/></center>
<br>

---
### Infographics: PROM Score and the Possible Relationship with Weather Conditions

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/Matplotlib_DataViz_SF12_PROMs_Score_)

_Key Skills: Python, matplotlib_

<div style="text-align: justify">
<b>PROMs are patient-reported outcome</b> measures following an operation or health treatment, often used to assess the quality of health care.
<br>
We evaluated, through some <b>infographics</b> made through Python, using the <b>matplotlib</b> and <b>Seaborn</b> libraries, the possible presence of a <b>relationship</b> between the <b>outcomes of mental and physical health status assessments</b> of a sample of patients, following surgery, and the <b>weather conditions</b> (light, humidity and temperature) relative to the time of questionnaire completion.
</div>
<br>
<center><img src="images/compitino_primaviz - Copy - Copya.png"/></center>
<br>

---
## Data Management

### Data Acquisition and Modeling: Competitive Pokémon Graph Database

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](https://github.com/giocoal/Competitive-Pokemon-Graph-Database)
[![View on Neo4j](https://img.shields.io/badge/Neo4J-View_on_Neo4J-lightgrey?logo=Neo4j)]()
[![View on Kaggle](https://img.shields.io/badge/Kaggle-View_on_Kaggle-blue?logo=Kaggle)](https://www.kaggle.com/datasets/giorgiocarbone/complete-competitive-pokmon-datasets-may-2022)
[![Open PDF](https://img.shields.io/badge/PDF-Read%20%20Report%20%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/Competitive-Pokemon-Graph-Database/blob/main/Project%20Report.pdf)
[![Open PDF](https://img.shields.io/badge/PDF-View%20%20Slides%20%20PDF-red?logo=adobe-acrobat-reader)](https://github.com/giocoal/competitive-pokemon-graph-database/blob/main/Project%20Slides.pdf)

_Key Skills: Python (Beautiful Soup, Scrapy, Selenium, Request), Neo4j, Data Acquisition, API, Web Scraping, Data Integration, Data Modeling, Graph Database_

<div style="text-align: justify">
Data Acquisition and Modeling: <b>Graph database</b> containing information related to <b>competitive Pokémon videogames</b>, <b>scraped</b> from various sources
<br> <br>
The idea behind the project is to create a <b>graph database</b> containing information related to the <b>competitive Pokémon videogame</b>, with particular reference to the Video Game Championship Series 12 rules, the official format in effect for official tournaments and events during the period February - August 2022 and valid for the Pokémon World Championship in London in August 2022. The goal is to obtain a useful <b>tool as a support for competitive play</b>, both for novice and experienced players. The different <b>Pokémon are placed in relation to the teammates, moves, tools and the basic statistics with which they are most frequently matched</b> within teams in competitive matches. For this reason, the choice on the type of database to be implemented fell on a graph database, implemented through <b>Neo4J</b>. The choice of the graph database allowed us to take advantage of its characteristic of being schema less, which allows us to create nodes, to model the different entities, and arcs, to model the various relationships, without following a predefined schema. The database was populated through data obtained through <b>API</b> and <b>Web Scraping</b>, appropriately integrated and processed.
</div>
<br>
<center><img src="images/DataManagementProject.jpg"/></center>
<br>

<center>© 2024 Carbone Giorgio. Powered by Jekyll and the Minimal Theme.</center>
