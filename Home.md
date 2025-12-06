# # Welcome to the DiviVue wiki!

## ### Basic Install Guide  

Create a blank Google Sheet and call it what you like.
Select Apps Script from the Extensions Menu.

![App Script](images/divivue-appscript.jpg)

***

Create the following files in Google App Script.

![Screenshot](images/divivue-0-1-file-layout.JPG)

Ensure the page names above are exactly the same. 
Note that Apps Script automatically adds GS or HTML to the end of the file, so be carful not to add the extension yourself and cause you file to have two extensions.   

***

Copy the Code from the latest release for each page into the Apps Script Editor.
Unfortunately Apps Script is a bit limited here, so here is no upload a file option. The easiest option is to just select all the code from matching file and copy and paste it into matching file in the Apps Script editor. 

***

Deploy the WebApp like the below example.   

![Screenshot](images/divivue-deploy.jpg)

On the first deployment you will need to give permission from your google account.

Once deployed copy and save the long link to your favourites. This is the link to the DiviVue WebApp.

***
## constants.gs Configuration

This file has the various setup configuration that user may need to change. Currently the only thing you may want to change here is Time Zone. 

***
## History Sheet Manual Configuration

We need to populate the history sheet for each stock you own to a date sometime before your first purchase. (I would backfill the data to a date before your first investment for all the stocks you have owned.)

The fist row is the heading row and should look the following. replace STOCK A etc with the stock code of your choice ie: BHP, ANZ, RIO etc.
  
A1 | Date | IOZ | STOCK A | STOCK B |

In A2 we will add the following Function to prefill dates and IOZ historic pricing (we are using IOZ as a comparison metric similar to the ASX 200).

=GOOGLEFINANCE("ASX:IOZ","price",DATE(2018,1,1),TODAY())

Note the function syntax and adjust the start date to your desired date range ie: start date before your first purchase. GOOGLEFINANCE(ticker, attribute, start_date, end_date, interval).

This well fill columns A and B with the date and IOZ price from your chosen start date till today.

In C2 we will add our first share that we own using the same start date but we wont include the dates in the sheet using the below Function. In the Below example we are looking up BHP from the same start date as above. Adjust for your desired stock.

=IFERROR(VLOOKUP(A2,GOOGLEFINANCE("ASX:BHP","price",DATE(2018,1,1),TODAY()),2,FALSE),"")

Continue to do the dame in D2, E2 etc for each stock you own. 

Your History Sheet should similar to below.
![History Sheet Example](https://raw.githubusercontent.com/garywatts/DiviVue.wiki/master/images/divivue-history-sheet-example.png)

Note If the stock is delisted there may not be data in GOOGLE FINANCE, (if you can suggest an alternate source of data we can manually add drop a note in the issues section) 

I am also looking for an automated method to fill stock history. Earlier attempts with GOOGLEFINANCE from the Apps Script WebApp were unsuccessful on large ranges of data, which is why we are doing this manually this first time. If you think can help here successfully consider a pull request to improve Divivue for all. 

### IMPORTANT
Once ALL historical data has been filled, select all the data and copy, then in A1 select "Edit" then "Paste Special" and select "Values Only".
Failure to clear the formulas and replace the cells with the values only will cause issues with the charts in the DiviVue WebApp.  

## Daily History Update

Back in the Apps Script editor select code.gs then select triggers (looks like an alarm clock) from the left sidebar. Create a daily trigger like below and choose a time before the start of trade. 

![Daily Trigger Example](https://raw.githubusercontent.com/garywatts/DiviVue.wiki/master/images/divivue-daily-trigger-example.png)


This will trigger the Function "updateHistorySheetDaily" to keep our history sheet up to date.

The latest date of Historical is mentioned on the About Page of the DiviVue WebbApp in the Debug section.
