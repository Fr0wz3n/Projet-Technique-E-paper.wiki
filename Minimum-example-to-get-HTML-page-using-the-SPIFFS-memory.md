* Include the libraries "WiFi.h" "FS.h""SPIFFS.h"
* Download the folder "[tools](https://github.com/Fr0wz3n/Projet-Technique-E-paper/blob/master/tools.zip)" and copy in your Arduino folder (usually Document/Arduino)
* Create a "data" folder in the same directory that your code and put your server file in it
* In the IDE open the "tools" window and click on "ESP32 Sketch Data Upload"
[![tuto.png](https://i.postimg.cc/tTb14V92/tuto.png)](https://postimg.cc/d7WQW3ky)
* Run your code


_Note : Here is an example of code you can use_ ([download](https://github.com/Fr0wz3n/Projet-Technique-E-paper/blob/master/minimal_html_server.zip))👍 
```Arduino
#include <WiFi.h>
#include "FS.h"
#include "SPIFFS.h"
#define FORMAT_SPIFFS_IF_FAILED true

const char* wifi_name = "Wifirst2"; //Your Wifi name
const char* wifi_pass = "wifirstisshit";    //Your Wifi password
WiFiServer server(80);                  //Port 80

void setup()
{
    Serial.begin(9600);
    if(!SPIFFS.begin(FORMAT_SPIFFS_IF_FAILED)){
        Serial.println("SPIFFS Mount Failed");
    }
    // Let's connect to wifi network 
    Serial.print("Connecting to ");
    Serial.print(wifi_name);
    WiFi.begin(wifi_name, wifi_pass);       //Connecting to wifi network

    while (WiFi.status() != WL_CONNECTED) { //Waiting for the responce of wifi network
        delay(500);
        Serial.print(".");
    }
    Serial.println("");
    Serial.println("Connection Successful");
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP());         //Getting the IP address at which our webserver will be created
    Serial.println("Put the above IP address into a browser search bar");
    
    server.begin();                         //Starting the server
}

void loop()
{
WiFiClient client = server.available();   //Checking for incoming clients
File webfile = SPIFFS.open("/serv.html");

  if (client)    // got client ?              
  {                             
    Serial.println("new client");   
    while (client.connected()) 
    {            
      if (client.available())                 //if there is some client data available
      {     
          if(!webfile || webfile.isDirectory()){
              Serial.println("- failed to open file for reading");
              return;
          } 
         
          while(webfile.available()){ // available : read until byte to read means until it reaches the end of the file
            client.write(webfile.read()); //send web page to client
          }  
        } 
      }
     }
    
      delay(2000);
 }
  
```


* SSID : 1 -31 characters
* PASSWORD : 8 - 63 characters

