Welcome to the PingMyFood wiki!

**Team 1 -- Ping My Food - The Food Network**
**IDEA** - To develop a food network that facilitates the food surplus zones and food deficit zones to efficiently collaborate and route food resources, to minimize the food wastage and hence hunger deaths, and also to build the People’s Food Network, a social network for food that enables Food Sharing between foodies and cooks, where the users are You, Me and Everyone.
(refer slides link too for more info)
[Google Slides Link](https://docs.google.com/presentation/d/1RGXqUKFrrVr56jXEJ8Xe85yLE1eiY1QM7t87K_ptzdk/edit?usp=sharing)

1. 12:30PM - Creating the login page for the website with four different type of users
	      And setting up the business intelligent systems as talked about in the slides 
2. 13:43PM - Login Page successfully created and decided on what topics to be learnt for the 
                  Trending Topics BI Model, Putting the model to training !
3. 13:58PM - The Trending Topics BI Model is now being trained to work for only the following 
      set of topics (later can be made scalable)
      * Vegetarian 
      * Non Vegetarian
      * Desserts
      * Italian Cuisine
      * Chinese Cuisine
      * Spanish Cuisine
      * Indian Cuisine
      * Drinks / Beverages
    
      We use semantic word clusters and recursive hierarchical K-Means to build the topic model and google's Word2Vec for word feature vector. 

      Scalability issues of the ML algo not handled for now
      **The UI Part  - The Cooks Panel** is being designed

4. 14:42PM - The base model obtained, but seeds falsely considered, reassigning topic seeds, putting to training again! (removing “Desserts” from list, due to noisy predictions)
** Current Output: ** 
   1. the ravioli's taste really sucks
      
      Category: desserts | Composition: 100.0
      Finer Category Compositions:
      desserts -> 100.0;

   2. the vodka was awesome
      
      Category: beverages | Composition: 100.0
      Finer Category Compositions:
      beverages -> 36.3187483261;
      beverage -> 32.9061255275;
      cocktails -> 30.7751261464;

   3. the fish tastes better
      
      Category: meat food| Composition: 100.0

   **AND**

   Back-end for **Cooks Panel** being developed - for **Asynchronous page** updation

5. 14:51PM - The model was build again and problem rectified

   1. the ravioli's taste really sucks
      
      Category: italian food | Composition: 40.4602677598
      Finer Category Compositions:
      italian food -> 52.4480171303;
      pasta -> 47.5519828697;

      Category: beverages | Composition: 39.7635273318
      Finer Category Compositions:
      drinks -> 50.3361166419;
      carbonated -> 49.6638833581;

      Category: meat food | Composition: 19.7762049084
      Finer Category Compositions:
      meat food -> 100.0;

   2. the noodles was spicy
      
      Category: chinese cuisine | Composition: 100.0
      Finer Category Compositions:
      chinese cuisine -> 100.0;

   **Topic Model Built !**

6. 16:14PM - The Cook Panel back-end with Ajax refresh completed and Final UI changes being made
   
   The Foodie Page with Chat Room Feature - Started to build
   
   Starting to build a Thrift Interface for the Topic Model to access Python code from PHP

7. 17.23PM - The Cook page completed fully
             
   In Foodie page getLocality being designed

   Thrift for php to python calls coding done, but testing pending.

8. 18.05PM - Setting up the local server for hosting the website from localhost.
   
   Started with building of the sentiment analysis engine, for automated scoring of the cooks or food items based on the reviews (using Yelp_Academic data set and finefoods.com data set for mining sentiments from food based review )

   Depending on the polarity, we score the cook and food items from 0 to 5.

9. 19:37PM - The sentiment analyzer model was built from Food reviews data set described above.
   
   Given any review text, scores are given based on the sentiment from 0 to 5, to the cook or food item

   1. **The dosa was crispy** - Score (4/5)
   2. **The fish fry stinks** - Score (1/5)
   3. **I chicken noodles tasted awful** - Score(0/5)
   4. **The juice was not cold** - Score(1/5)
   
   The Foodies page redirecting based on locality feature being implemented in UI

   Next step to build the Thrift interface to forward php calls to python for the sentiment based automatic food or cook rating system.

10. 21.16PM - Thrift Python server and php client for ratings system coded, need to test them yet
    
    Aggregation of sentiment scores from different reviews into a overall rating score done.    
          
    Creating the **UI** and building the **Back-end** for the **Chat-room** for foodies in a particular locality. 
11. 22.53PM - Resolving the Database issues for Foodie redirect and trying to resolve the Thrift interface problem for the php code. (Some thrift library linking issues).

12. 01.08AM - Forgot to Log on time.
    
    Finally the bug with the thrift interface between php and python was fixed !
    (Thrift Version Problem) and directory structure problem

    Both **Top Trending Topics** and **Automated Cook or Food Item Rating System** where tested without GUI and verified of the correctness.

    Gensim modified to handle sentences, than just words (Gensim is one of the ML tools that is used for Top Trending topics prediction)
    
    The **locality based cooks display** for each foodie was designed in the **UI** and **Back-end**.

13. 1:46AM - Formatting Cooks display in the UI part and started with building the locality wise chat room.
    **Setting up stuff needed to integrate the Top Trending Food, BI system with Chat room feed**

14. 2:45AM - Done with the locality based chatroom in both UI and Back-end
    
    Added the project code to gitHub repo with Readme.
    [GitHub Repo](https://github.com/tpsatish95/PingMyFood)

    Now integrating the Top Trending Food BI with ChatRoom to predict the trending food items in the food network of that locality.
15. 3:31AM - Integration of ChatRoom with Trend Analysis BI done, with thrift php calls being converted to python calls to the topic analysis modeler.

    Some modifications to the UI are being made to make it look more elegant.

16. 4:15AM - The provision for the foodie to write out reviews has been incorporated in UI and the backend work is under progress.
    
    These reviews will serve as the data based on which the Cook or Foodie Rating module works; So the automated Cook or Foodie Rating BI model has been all set for integration with the ratings system, as and when reviews are written the star rating of the cook or food item is updated.

    Integration part is yet to be done.

17. 6:09AM -The Reviews posting part is done in the backend too, need to fix some UI.
    
    The automated Star rating part has been integrated with PHP through thrift and converted python calls to php calls. Now dynamic DB updation and Star rating display is being worked on.
      
    And had some sleep!

18. 7:05AM - **The automated rating BI has been integrated completely with the UI** and DB dynamic updation also taken care of.
    
    With this the back-end code for one half of the system, **Food Sharing and The People's Food Network** has been completed. 

    We still have a lot of UI refinement to be done to make it look much better.

19. 7.54AM - Real time locality based food trend update has been implemented.
    
    Still working on the UI refinement part !
20. 8.55AM - Finalizing about the B-Model and laying it down on the canvas.
    
    We have decided to limit our prototype to one half of the system as the other half of **Surplus food routing and networking** shares the same UI but with different user fields and not does not involve any BI models, we are concentrating on the UI of the current system.

21. 10.46AM - Reviewing the B-Model and Giving final touches to the UI, the final prototype.

22. 12.16PM - B-Model Finalized and Testing the prototype.

23. 12.40PM - We are done with the basic model !! That's it for now, and Thanks for being tuned in !
    This really was a great environment for us to get the wheels of our Start-Up rolling.
    All your inputs were really valuable ! :)