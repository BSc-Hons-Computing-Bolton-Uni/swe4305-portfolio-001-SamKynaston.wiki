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
<h2>Classes</h2>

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