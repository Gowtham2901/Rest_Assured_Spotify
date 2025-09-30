RestAssuredSpotifyFramework

A Java-based REST API automation framework for testing Spotify APIs using Rest Assured. The framework supports testing endpoints for authentication, playlists, and more, with organized utilities for configuration, token management, and logging.

Project Structure
RestAssuredSpotifyFramework/
 └── src
     └── test
         ├── java
         │   ├── endpoint
         │   │   ├── AuthEndpoint.java
         │   │   ├── PlaylistEndpoint.java
         │   ├── payload
         │   │   ├── PlaylistRequest.java
         │   │   ├── PlaylistResponse.java
         │   ├── test
         │   │   ├── BaseTest.java
         │   │   ├── PlaylistTest.java
         │   ├── utils
         │       ├── ConfigLoader.java
         │       ├── TokenManager.java
         │       ├── LoggerUtil.java
         └── resources
             ├── config.properties
             └── log4j2.xml

Features

Authentication Handling: Manage Spotify access tokens with TokenManager.

Playlist APIs: CRUD operations for Spotify playlists via PlaylistEndpoint.

Reusable Test Base: BaseTest provides common setup and configuration.

Configuration Management: Centralized config.properties for environment settings.

Logging: Detailed logs using LoggerUtil and log4j2.xml.

Payload Management: Request/response POJOs in payload package.

Prerequisites

Java JDK 11 or higher

Maven

Internet connection for Spotify API

Spotify Developer Account & registered App

Getting Started

Clone the repository

git clone https://github.com/your-username/RestAssuredSpotifyFramework.git
cd RestAssuredSpotifyFramework


Update Configuration

Edit src/test/resources/config.properties:

client_id=YOUR_SPOTIFY_CLIENT_ID
client_secret=YOUR_SPOTIFY_CLIENT_SECRET
base_url=https://api.spotify.com/v1


Run Tests

Using Maven:

mvn clean test


Or from your IDE by running test classes like PlaylistTest.

How to Add a Test

Create a new test class in src/test/java/test.

Extend BaseTest.

Use endpoints from the endpoint package.

Add assertions using TestNG or JUnit.

Logging


Logs are configured via log4j2.xml and output to the console. You can also configure file-based logging if needed.
