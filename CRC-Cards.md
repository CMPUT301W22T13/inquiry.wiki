
# QRCode
## Responsibilities
* Have a string encoded 
* Have details associated with it
## Collaborators
* Owner
* Player
* Location 
* Photo
# PlayerStorage 
## Responsibilities
* Store QR Hashes for Player
* Return min and max qr codes
* Return total score value
* Return total number of hashes
## Collaborators
* Player
* QRCode
* LeaderBoard
# PlayerDatabase 
## Responsibilities 
* Store Players 
## Collaborators
* Owner 
* Player 
# QREntry
## Responsibilities
* Store QRCode
* Store location
* Store comments
* Store images if wanted
* Store date
## Collaborators
* QRCode
* Location
* Player
# Player
## Responsibilities
* Creates QREntries
* Create comments
* Provide own information
* Share Game Status
## Collaborators
* LeaderBoard
* QREntry
* Owner
* Game Status
* PlayerStorage
* Player Database
# GameStatus 
## Responsibilities 
* Show specific player’s QR codes
* Be accessible through a QR code
## Collaborators
* Player 
* QR Code
# LeaderBoard
## Responsibilities
* Present highest scoring players
## Collaborators
* Player
* Owner
* Player Storage
# Owner
## Responsibilities
* Delete bad QR codes
* Delete players
* View players’ profiles
* View player’s rankings 
## Collaborators
* Hash storage
* Player 
* Player Storage 
# Photo
## Responsibilities
* Contain an image linked to a QRCode
## Collaborators
* QRCode
* Player
# Map
## Responsibilities
* Be interactive 
* Display locations from a QRCode
## Collaborators 
* Player 
* QR codes 
* Location
# Location 
## Responsibilities
* Be connected to a QR code
* Store latitude and longitude
## Collaborators
* Player 
* QR code
# AppUser
## Responsibilities
* Stores details about a logged in Owner or Player
* Allow logging in from other devices without passwords
* Generate a log in QR code
## Collaborators
* Owner
* Player
# Comment 
## Responsibilities 
* Have words
* Be associated with a QR code
## Collaborators
* Player
* QR code
# Score/Ranking
## Responsibilities
* Calculate the score of each player for all types of score
* Return the ranking of the player for: Highest Score, number of QRs, Score Sum
* Update LeaderBoard
## Collaborators
* Player Database
* LeaderBoard
