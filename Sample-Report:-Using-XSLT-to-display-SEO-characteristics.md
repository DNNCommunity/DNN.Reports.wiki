**This sample will only work for versions higher than Reports 06.00.00!**

The sample report in this short tutorial uses XSLT to display the SEO Characteristics of the site. If the texts are too long they get displayed in red.

1.	Go to a Reports module.
2.	Select ![](/DNNCommunity/DNN.Reports/blob/development/wiki.images/Settings-Gear-on-Black.png?raw=true) **Manage** > ![](/DNNCommunity/DNN.Reports/blob/development/wiki.images/Settings-Gear-on-White.png?raw=true) **Settings** from the module actions menu.
3.	Go to the **Data Source Settings** section of the **Report Settings** tab.
4.	In the **Title** text box, enter `SEO Characteristics`. 
5.	At **Active Data Source**, select **DotNetNuke Data Source**. 
6.	In the **Query** text box, enter the query below:  
SELECT T.Title AS Title, T.Description AS Description, T.KeyWords AS Keyword 
FROM {oQ}Tabs AS T 
WHERE T.Title  <> ''
![](/DNNCommunity/DNN.Reports/blob/development/wiki.images/Sample-Report-Using-XSLT-To-Display-SEO-Characteristics-1.png?raw=true)
7.	Go to the **Display and Caching Settings** section and mark ![](/DNNCommunity/DNN.Reports/blob/development/wiki.images/Checkbox-Checked.png?raw=true) the **Show Info Pane** and **Auto Run Report** check boxes.
8.	At **Active Visualizer**, select **XSL Transformation Visualizer**.
9.	In the **Location: (Enter The Address Of The Link)** text box, enter `https://raw.githubusercontent.com/DNNCommunity/DNN.Reports/development/wiki.images/DNN%20Reports.xsl`.
![](/DNNCommunity/DNN.Reports/blob/development/wiki.images/Sample-Report-Using-XSLT-To-Display-SEO-Characteristics-2.png?raw=true)
9.	Click the **Update** button.

![](/DNNCommunity/DNN.Reports/blob/development/wiki.images/Sample-Report-Using-XSLT-To-Display-SEO-Characteristics-3.png?raw=true)  
*Sample Report: Using XSLT to display SEO characteristics*
