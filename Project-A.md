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
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Artist Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Luna Shadows</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Neon Mirage</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Echo Phantom</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Synth Horizon</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Velvet Echoes</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Astral Drift</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Celeste Nova</td>
    </tr>
    <tr>
      <td>8</td>
      <td>Serenity Waves</td>
    </tr>
    <tr>
      <td>9</td>
      <td>Crimson Tide</td>
    </tr>
    <tr>
      <td>10</td>
      <td>Starlight Reverie</td>
    </tr>
  </tbody>
</table>

## Songs
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Song Name</th>
      <th>Artist</th>
      <th>Plays</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Midnight Echo</td>
      <td>Luna Shadows</td>
      <td>3200</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Neon Dreams</td>
      <td>Neon Mirage</td>
      <td>2800</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Lost in Time</td>
      <td>Echo Phantom</td>
      <td>3500</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Electric Pulse</td>
      <td>Synth Horizon</td>
      <td>2900</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Echoes of You</td>
      <td>Velvet Echoes</td>
      <td>3100</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Shattered Illusions</td>
      <td>Astral Drift</td>
      <td>3300</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Celestial Voyage</td>
      <td>Celeste Nova</td>
      <td>3700</td>
    </tr>
    <tr>
      <td>8</td>
      <td>Waves of Serenity</td>
      <td>Serenity Waves</td>
      <td>3000</td>
    </tr>
    <tr>
      <td>9</td>
      <td>Crimson Horizon</td>
      <td>Crimson Tide</td>
      <td>3400</td>
    </tr>
    <tr>
      <td>10</td>
      <td>Starlit Reverie</td>
      <td>Starlight Reverie</td>
      <td>3600</td>
    </tr>
  </tbody>
</table>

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
## Artist Class
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.29.48.png)
## Song Class
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.30.36.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.30.52.png)
## Playlist Class
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.31.12.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.31.25.png)
## Formatter & Colours Class
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-04%20at%2013.30.20.png)
## Main Class
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-18%20at%2013.42.09.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-18%20at%2013.42.25.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-18%20at%2013.42.42.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-18%20at%2013.42.58.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-18%20at%2013.43.08.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-18%20at%2013.43.19.png)
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Classes/Screenshot%202025-03-18%20at%2013.43.28.png)

# Unit Testing
## Code
![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Testing/Unit%20Test%20Code%201.png)

![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Testing/Unit%20Test%20Code%202.png)

## Results

![](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-SamKynaston/blob/main/Projects/ProjectA/Screenshots/Testing/Unit%20Test%20Results.png)
