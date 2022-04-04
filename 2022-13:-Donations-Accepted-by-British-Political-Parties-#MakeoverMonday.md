**2022/13: Donations Accepted by British Political Parties #MakeoverMonday**

This dataset contained the records of the Donations accepted by the British political parties for their election. As part of my Coursera Tableau course #MakeOverMonday, I explored the data and came up with a few visualizations that would assist the viewer in quickly grasping some of the most important aspects of the data.

I have started with exploring data, cleaning the data, and then importing it into Tableau Desktop and working with the data. Since I am more confident with my Excel skills, therefore, I did the cleaning in Excel before taking it to Tableau.

Following are some of the data cleaning steps I have taken:

1. 6 records with zero "0" for the Value column were removed
2. Removed the currency sign from the value column and the commas were removed and two decimal digits were added to far-right
3. Cleaned the date field by synching it to one format "mm/dd/yyyy"
	Challenges:
	1. Over a thousand records without a date
	2. Two format of date, majority were "mm/dd/yyy", but some were "dd/mm/yyyy", and simple Excel options did not work, so I had to create 3 columns and extract the "dd", "mm", "yyyy" in to three different columns using the "=left() and Mid()" excel functions. Then I joined the three columns into one and deleted the original date and the three columns I created.
	3. To all the  missing date values "N/A" was assigned
4. "IsIrishSource": Had True, False and Blank, changed the Blank to "N/A"

I have then published the results to the "Tableau Public" platform, you can find the assignment from the following link [Tableau Public](https://tabsoft.co/36SkWpc)

Here is a screenshot of the assignment

![](https://github.com/sediq-khan/Donations-Accepted-By-Political-Parties-in-the-UK/blob/main/assigment_Screenshot.png)