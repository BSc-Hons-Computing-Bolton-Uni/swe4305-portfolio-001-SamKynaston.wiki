# Learning Objectives
👉 LO2 - Construct logically and syntactically correct programs by utilising appropriate programming constructs, notations and conventions<br>
👉 LO3 - Demonstrate systemic testing of programmed solutions to identify and correct syntax, semantic and logical errors<br>
👉 LO4 - Present effective use of modelling standards to represent system structure, behaviour and interaction

# Project Brief
👉 Your task is to develop a basic java console application that will emulate the main features of a music
streaming service such as Spotify or Apple Music. You should code a basic application that is able to store a
list of song objects. Each song object should be able to store the artist’s name, the song title, and the current
number of times the song has been played.
<br><br>
👉 Your application should have the following features:

        1. Add a new song to a list of songs;
        2. Remove a song from the list of songs;
        3. Print a list of all songs stored;
        4. Print a list of songs over a given number of plays

# Sample Data
⛔️ **Custom Data Must Be Used!**

## Artists
<table> <thead> <tr> <th>ID</th> <th>Artist Name</th> </tr> </thead> <tbody> <tr><td>1</td><td>The Weeknd</td></tr> <tr><td>2</td><td>Ed Sheeran</td></tr> <tr><td>3</td><td>Post Malone</td></tr> <tr><td>4</td><td>Harry Styles</td></tr> <tr><td>5</td><td>Lewis Capaldi</td></tr> <tr><td>6</td><td>Imagine Dragons</td></tr> <tr><td>7</td><td>Justin Bieber</td></tr> <tr><td>8</td><td>Billie Eilish</td></tr> <tr><td>9</td><td>Drake</td></tr> <tr><td>10</td><td>Coldplay</td></tr> <tr><td>11</td><td>Swae Lee</td></tr> </tbody> </table>

## Songs
<table> <thead> <tr> <th>ID</th> <th>Song Name</th> <th>Artist</th> <th>Plays</th> </tr> </thead> <tbody> <tr><td>1</td><td>Blinding Lights</td><td>The Weeknd</td><td>4.82B</td></tr> <tr><td>2</td><td>Shape of You</td><td>Ed Sheeran</td><td>4.34B</td></tr> <tr><td>3</td><td>Sunflower</td><td>Post Malone & Swae Lee</td><td>3.80B</td></tr> <tr><td>4</td><td>As It Was</td><td>Harry Styles</td><td>3.86B</td></tr> <tr><td>5</td><td>Someone You Loved</td><td>Lewis Capaldi</td><td>3.89B</td></tr> <tr><td>6</td><td>Believer</td><td>Imagine Dragons</td><td>3.42B</td></tr> <tr><td>7</td><td>Stay</td><td>The Kid Laroi & Justin Bieber</td><td>3.54B</td></tr> <tr><td>8</td><td>Bad Guy</td><td>Billie Eilish</td><td>2.72B</td></tr> <tr><td>9</td><td>One Dance</td><td>Drake ft. Wizkid & Kyla</td><td>3.62B</td></tr> <tr><td>10</td><td>Yellow</td><td>Coldplay</td><td>2.99B</td></tr> </tbody> </table>

# UML Diagram
## Use-Case Diagram
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Design/Use-Case%20Diagram.png)
## Class Diagram
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Design/SWE4305%20UML%20ProjectA.drawio.png)

<details>
    <summary>🚀 Click to View the UML Code for this</summary>

    ---
    title: Project A
    ---
    classDiagram
    class Artist {
        -int ID
        -String Name
        +SetID(int ID)
        +SetName(String name)
        +GetID() int
        +GetName() String
    }

    class Playlist {
        -int ID
        -ArrayList Playlist
        +SetID(int ID)
        +AddSong(Song Song)
        +RemoveSong(Song Song)
        +GetSize() int
        +IsSongInPlaylist(Song Song) boolean
        +GetSongs() ArrayList
        +PrintPlaylist()
    }

    class Song {
        -int ID
        -String Name
        -Artist Artist
        -int Plays
        +SetID(int ID)
        +SetName(String Name)
        +SetArtist(Artist Artist)
        +SetPlays(int Plays)
        +GetID() int
        +GetName() String
        +GetArtist() Artist
        +GetPlays() Plays
    }

    Playlist --o Song
    Song --o Artist
</details>

# Data Structure
## Artist Class
    ID (Int)
    Name (String)
## Song Class
    ID (Int)
    Title (String)
    Artist (Artist Class)
    Play Count (Int)
## Playlist Class
    ID (Int)
    Playlist (ArrayClass<Song>)

# Classes
<h3>Artist Class</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.29.48.png" width="400"/>
</p>

<h3>Song Class</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.30.36.png" width="300"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.30.52.png" width="300"/>
</p>

<h3>Playlist Class</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.31.12.png" width="300"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.31.25.png" width="300"/>
</p>

<h3>Formatter & Colours Class</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.30.20.png" width="400"/>
</p>

<h3>Main Class</h3>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Main/1.png" width="250"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Main/2.png" width="250"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Main/3.png" width="250"/>
</p>
<p>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Main/4.png" width="250"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Main/5.png" width="250"/>
  <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Main/6.png" width="250"/>
</p>

# Unit Testing
## Code
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Testing/Unit%20Test%20Code%201.png)

![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Testing/Unit%20Test%20Code%202.png)

## Results
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Testing/Unit%20Test%20Results.png)

# Blackbox Testing
<table>
   <tr>
       <th>Test ID</th>
       <th>Description</th>
       <th>Expected Result</th>
       <th>Real Result</th>
       <th>Description of Result</th>
   </tr>
   <tr>
       <td>1</td>
       <td>Run the program and choose to initialise the playlist.</td>
       <td>Playlist is created and available for management.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/1.png" alt="Test 1"></td>
       <td>Playlist initialises fine as signified by the menu reposting itself. In the future, a message could be sent to clarify creation further.</td>
   </tr>
   <tr>
       <td>2</td>
       <td>Select "View All Songs".</td>
       <td>All songs from the sample list are displayed.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/2.png" alt="Test 2"></td>
       <td>All songs are listed based on the order they were created in.</td>
   </tr>
   <tr>
       <td>3</td>
       <td>View songs with more than 3.5 billion plays.</td>
       <td>Only songs with plays &gt; 3.5B are displayed.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/3.png" alt="Test 3"></td>
       <td>Songs with more than 3.5 billion plays are listed while the rest are ignored. In the future, could make it so there's colour differences per each value to make things look clearer.
   </tr>
   <tr>
       <td>4</td>
       <td>Add a new song with valid inputs.</td>
       <td>New song appears in the songs list.</td>
       <td>
           <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/4-1.png" alt="Test 4-1">
           <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/4-2.png" alt="Test 4-2">
       </td>
       <td>Song "Test" is created with 4,000,000 views and its Artist set to Swae Lee. As seen in the second screenshot, it lists properly in the songs list.</td>
   </tr>
   <tr>
       <td>5</td>
       <td>Remove an existing song.</td>
       <td>Song is deleted from the songs list.</td>
       <td>
           <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/5-1.png" alt="Test 5-1">
           <img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/5-2.png" alt="Test 5-2">
       </td>
       <td>Song with ID 11 is removed as seen in the second screenshot. Could make the process more transparent in the future by providing a message signifying song deletion.</td>
   </tr>
   <tr>
       <td>6</td>
       <td>Add a new artist with a valid name.</td>
       <td>Artist is added to the list of artists.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/6.png" alt="Test 6"></td>
       <td>Artist with name John Smith is created successfully as seen in the screenshot. In the future, could provide a message signifying completion.</td>
   </tr>
   <tr>
       <td>7</td>
       <td>Remove an existing artist.</td>
       <td>Artist is removed from the list.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/7.png" alt="Test 7"></td>
       <td>Removed Artist with ID 11 (John Smith, created above) successfully. In the future however, I could implement a message to make such clearer.</td>
   </tr>
   <tr>
       <td>8</td>
       <td>Manage playlist: View songs in the playlist.</td>
       <td>Songs currently in the playlist are shown.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/8.png" alt="Test 8"></td>
       <td>When the playlist is just initialised, it will display an error stating that the playlist is empty.</td>
   </tr>
   <tr>
       <td>9</td>
       <td>Manage playlist: Add a song not already in playlist.</td>
       <td>Song is added to the playlist.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/9.png" alt="Test 9"></td>
       <td>However, when a song is added, it'll display the song(s) in the playlist instead of the error.</td>
   </tr>
   <tr>
       <td>10</td>
       <td>Manage playlist: Attempt to add a duplicate song.</td>
       <td>Song is not listed as an option (already added).</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/10.png" alt="Test 10"></td>
       <td>It's virtually impossible for the user to add a duplicate song because songs that are already in a playlist do not show in the menu.</td>
   </tr>
   <tr>
       <td>11</td>
       <td>Manage playlist: Remove a song from the playlist.</td>
       <td>Song is removed from the playlist only.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/11.png" alt="Test 11"></td>
       <td>Removes successfully and goes back to the playlist management menu. In the future, I could implement a message signifying removal.</td>
   </tr>
   <tr>
       <td>12</td>
       <td>Select option 0 from main menu to terminate the program.</td>
       <td>Program exits cleanly.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/12.png" alt="Test 12"></td>
       <td>Program terminates gracefully.</td>
   </tr>
   <tr>
       <td>13</td>
       <td>Input a value higher than menu options.</td>
       <td>Error message is shown and menu re-prompts.</td>
       <td><img src="https://raw.githubusercontent.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/main/Projects/ProjectA/Screenshots/Testing/Blackbox/13.png" alt="Test 13"></td>
       <td>When selecting a value greater than the amount of options in the menu, it'll simply just repeat. In the future, I could implement a message signifying such.</td>
   </tr>
</table>

# Evaluation

- I think that by implementing the ability to save playlists to JSON files, I would've saved the user a lot of time by not having them redo their playlists each time the application was restarted. 

- By linking songs to real MP3 files, I could've implemented a way for the system to launch those files in the user's default music player. This would've made the program far more functional and would've allowed the user to actually listen to songs.

- I could've implemented a dedicated menuing system with the ability to go back, forward or home. This would've mediated one of the worst issues with navigating through console apps: inputs. I could've also linked it to the arrow keys as shortcuts. I believe this would've made the app significantly easier to use for the user and would've saved them a lot of time.

- I could've allowed the user to rename playlists and have multiple at once. This would've been a quality of life feature that would've allowed the user to store music in different playlists based on theme, name, etc. I could've then added a way to allow the user to share that JSON to their friends so they can exchange playlists. This would've emulated a social feature of other playlist apps and would've made the app far more social and relatable.

- User accounts! I could've added a way for users to have their own user accounts linked with their unique playlists. I could've then stored such details in a database or locally in a JSON (with a hashed password). This would've then allowed the app to have been used by multiple people in the same household who may use the device.

# Video Presentation
[![Watch the video](https://img.youtube.com/vi/axXd9TSw4Z4/0.jpg)](https://youtu.be/axXd9TSw4Z4)