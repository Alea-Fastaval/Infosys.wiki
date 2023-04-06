### POST `/api/v:version:/user/:id:`  
`:version:` - integer versionsnummer (3 er nyeste)  
`:id:` - deltagernummer  

Request vars:  
pass - deltager kode  

Response JSON:  
```json
{
  "id": 1234, // integer - deltagernummer 
  "name": "string", // fulde navn
  "checked_in": 0, // 1 = ja, 0 = nej
  "messages": "string", // felt med beskeder specifikt til deltageren
  "sleep": {
    "id": 1,
    "access": 0, // 1 = har sovebillet, 0 = ingen sove billet
    "mattress": 0, // 1 = har lejet madras, 0 = ikke lejet madras
    "area_name": "string", // navn på sovesal
    "area_id": "string", // id på soveområde
  }
  "category": string, // navn på brugerkategori
  "food": [
    {
      "time": 1234, // integer - unix timestamp
      "time_end": 1234, // integer - unix time stamp
      "title_da": "string", // mad kategori
      "title_en": "string", // kategori engelsk
      "food_id": 1234, // integer - kategori id
      "time_id": 1234, // integer - id for madtid
      "text_da": "string", // kort beskrivelse af mad
      "text_en": "string", // kort beskrivelse af mad på engelsk
      "received": 0, // 0 = ikke udleveret
    }
  ], 
  "wear": [
    {
      "amount": 0, // integer - antal
      "title_da": "string", // navn på wear (inklusiv størrelse og model etc.)
      "title_en": "string", // engelsk navn på wear
      "wear_id": 0, // integer - id på wear
      "received": 0, // integer - 1 = udleveret, 0 = ikke udleveret
    }
  ],
  "scheduling": [ elementer er sorteret efter start tidspunkt
    {
      "type": "string", // 'activity' | 'gds',
      "activity_type": "string", // 'gds' | 'spilleder' | 'rolle' | 'braet' | 'ottoviteter' | 'junior' | 'system'
      "id": 1234, // integer - id på aktivitet eller gds opgave
      "schedule_id": 1234, // integer - id på afvikling eller gds tjans
      "title_da": "string", // navn på aktivitet eller gds opgave
      "title_en": "string", // navn på engelsk
      "start": 1234, // integer - unix time stamp
      "stop": 1234, // integer - unix time stamp
      "room_da": "string", // navn på lokale
      "room_en": "string", // lokale navn på engelsk
      
      "play_room_id": 0, // integer - spillokale id for spilledere
      "play_room_name": "string", // lokale navn for spilledere

      "meet_room_id": 0, // integer - mødelokale for spilstart
      "meet_room_name": "string", // navn på mødelokale for spilstart
    }
  ],
  "barcode": 1234, // integer - nummer til stregkode
  "otto_party": [], // array af fest relaterede elementer (bruges ikke længere)
  ""
}
```
***
### POST `/api/user/:id:/register`  
`:id:` - deltagernummer  

Request vars:  
data - JSON structure that contains one of the following entries:  
gcm_id  
apple_id

or have a JSON request body containing the same information as above.  
Example:
```json
{
  "gcm_id": "<token>"
}
```

*should probably add a password check or something

Response:  
400 - user doesn't exist  
500 - an internal error happened while trying to register and message the user
200 - success
***
### POST `/api/messages/:id:`  
`:id:` - deltagernummer  

Request vars:  
pass - deltager kode  

Response JSON:  
```json
[
  {
    "sent_time": integer // Unix time stamp
    "en": string // Message text in English
    "da": string // Message text in Danish
  }
]
```
***
### POST/GET `/api/boardgameloans/:id:`
`:id:` - deltagernummer

Response JSON:  
```json
[
    {
        "boardgame_id": integer // ID of the boardgame
        "loan_time": integer // Unix timestamp for time of lending the game
        "return_time": integer|null // Unix timestamp for time of returning the game or null if still in use
    }
]
```