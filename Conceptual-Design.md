# **Problem definition:**
Design an automated musical bot which should be user friendly and affordable and also it should be portable so that the cost of the bot should not exceed Rs. 5000 and should be prepared within 4 months of time period, size of the bot should be around 40 cm x 20 cm such that the weight of the bot should not exceed 1 kg and the instrument played by the bot should be xylophone and battery backup should be appropriate. With all these objectives and constraints the bot should play only moderate tunes for about 1 min. The bot should play 2 tunes and should identify the proper and definite keys of the instrument and change the musical tune automatically. The movement of the arms of the bot should be synchronized with the musical tune and after the completion of tune there should be indication.

### **Black box**
|Inputs|Outputs|
|------|-------|
|Musical tune (entered by user)|Musical tune| 
|AC (electrical energy)	|Sound energy|

###  **Functions**
1.	The bot can play up to 2 tunes.
2.	The bot should be able to identify the keys of element.
3.	The movement of the arms should be synchronized.
4.	The bot should play for about 1 min.
5.	After the completion of the tune there should be an indication.
6.	The bot should be able to hold the  mallet.

****Function 1****:The bot can play up to 2 tunes.	
* Sub function : Entering the type of tune(ACCEPTING)
* Mean 1: Bluetooth
* Mean 2: Manually 
* Mean 3: voice recognition


****Function 2****:The bot should be able to identify the keys of element.
* Sub function : Identification of keys
* Mean 1:IR sensors
* Mean 2: colour detector  
* Mean 3: by dimensional analysis

****Function 3****:Design of bot
* Sub function : Number of arms
* Mean 1: Two arm bot.
* Mean 2: Single arm bot.
* Mean 3: -----

**Function 4:** Playing of tune 
* Sub function : holding of mallets
* Mean 1: through screws. 
* Mean 2 : end effector.
* Mean 3:clamps.

****Function 5****: After the completion of tune there should be an indication.
* Sub function : Indication
* Mean 1:Beep
* Mean 2: LED 
* Mean 3: Display
  
### Morphological Chart:
| Sub Function |Mean 1	|Mean 2|Mean 3|
|--------------|---------|------|-----|
|Entering the type of tune(ACCEPTING)|Bluetooth| Manually |Voice recognition| 
|Identification of keys| IR sensors |Colour detector |Dimensional analysis| 
|Number of arms|Two arm bot |	Single arm bot |-------------|
|holding of mallets|  screws	|  end effector	| clamps|
|Indication |Beep |LED |	Display|
 
# **Glass Box:**
|User enter tune|Bot recognition.|
|----------------|---------------| 
|Identifies the tune|Detects the key.|  
|Movement of arms|synchronized between the arms.|
|Completion of tune |Indication.|  




