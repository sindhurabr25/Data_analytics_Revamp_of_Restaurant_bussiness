# Data_analytics_Revamp_of_Restaurant_bussiness
### Project Details
The customer is looking for revampling his business. He is making losses and he is seeking advice to make needed changes to reduce losses and make profit in his restaurant. We look into the data and search for patterns,what kind of practice a good 5-star restaurant performs.
who are making profit. we need to determine certain metrices to identify the star restaurants and generate recommendations.
### Restaurant dataset with following fields
*  Restaurant Name  
*    Country Code         
*    City                
*    Address            
*  Locality             
*   Locality Verbose     
*   Longitude             
*   Latitude             
*   Cuisines             
*  Average Cost for two
*  Currency             
*  Has Table booking     
*  Has Online delivery    
*  Price range          
*  Aggregate rating     
*  Rating color        

*  Rating text           
*  Votes

  ## Task performed
 * Importing the needed library in Pyhone and reading the data files
<img width="658" height="139" alt="Capture1" src="https://github.com/user-attachments/assets/2899bee6-55ac-4c0a-a5db-bf4c0a1dc5b3" />

 * Performed preliminary data inspection and reported the findings as the structure of the data, missing values, duplicates cleaning variable names etc.
<img width="487" height="560" alt="Capture2" src="https://github.com/user-attachments/assets/3f0b2e70-2d45-40fe-84ca-1c77a592164e" />

 * Identified and removed duplicates values
 <img width="605" height="365" alt="Capture3" src="https://github.com/user-attachments/assets/08b1e1a5-e632-4d6d-a9a5-32ca608ffe49" />
 <img width="1180" height="771" alt="Capture4" src="https://github.com/user-attachments/assets/66a7b4bf-248f-4f29-a3c6-f72caa44719c" />

   
* Explored the geographical distribution of the restaurants, found the number of minimum and maximum no of restautrant in the citises.
  <img width="809" height="343" alt="Capture5" src="https://github.com/user-attachments/assets/2da04e39-18ad-4b8e-8115-ff1e1b173be5" />

  
* Explore how rating are distributed overall using a histogram.
  
     1. sns.histplot(...): Creates a histogram (and optionally a KDE curve).
     2. df_cleaned['aggregate_rating']: Selects the column you want to plot.
     3. bins=20: Splits the data into 20 intervals (bars).
     4. kde=True: Overlays a smooth curve (Kernel Density Estimate) to show the distribution shape.
<img width="980" height="686" alt="Capture6" src="https://github.com/user-attachments/assets/b3fdb954-4376-4c45-88f9-fc1520cf95c8" />

*  Bars showing how frequently ratings fall into each range.
    
*  Determine the franchise with the most national presence. Count the number of unique cities each restaurant is present in. Get the restaurant with the most national presence.
<img width="836" height="220" alt="Capture7" src="https://github.com/user-attachments/assets/f9102a2a-a134-4a91-a2fb-a8131fc2b6a2" />


 *  Get the ratio between restaurants that allow table booking vs that do not allow table booking?
<img width="739" height="432" alt="Capture8" src="https://github.com/user-attachments/assets/70ee3937-15ed-4c14-aeca-c94ce5e9d299" />

 
*  percentage of restaurants providing online delivery
 <img width="700" height="368" alt="Capture9" src="https://github.com/user-attachments/assets/990059ea-d3e5-4f2f-a2ff-345ffea3be23" />

* Is there a difference in no. of votes for the restaurants that deliver and the restaurant that don’t?

<img width="588" height="473" alt="Capture10" src="https://github.com/user-attachments/assets/5de18fee-9c17-4d8c-b1a1-5a79a63c174d" />

Yes there a difference in no. of votes for the restaurants that deliver and the restaurant that don’t. Those who provide online delivery option are given more votes.

* List the top 10 cuisines served.
 <img width="638" height="481" alt="Capture11" src="https://github.com/user-attachments/assets/6ea9067a-2ab2-4eff-b10a-070a48e9e0fc" />

* What is the maximum and minimum no. of cuisines that a restaurant serves? Also, what is the relationship between No. of cuisines served and Ratings.
<img width="840" height="409" alt="Capture12" src="https://github.com/user-attachments/assets/0d8ac3a5-33a6-44d6-b64b-9bb49e705ccc" />


*  Analyze the relationship between the number of cuisines served and the ratings
<img width="837" height="178" alt="Capture13" src="https://github.com/user-attachments/assets/2f0a4502-4f36-4d3d-a01b-31bfc30d41ab" />

* plot the relationship using plotting library such as matplotlib or seaborn
<img width="916" height="746" alt="Capture14" src="https://github.com/user-attachments/assets/54035508-26c6-43db-b15f-51f4900e07f4" />


