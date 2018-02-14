## Studio
* [ ] Record microphone
* [ ] Choose local file
* [ ] Retry recording
* [ ] Multiple takes
* [ ] Enter metadata
* [ ] Show [waveform](#waveform-generation)
* [ ] Upload

## Browse Clips
* [ ] Organized by metadata
* [ ] Show waveforms

## Metadata
* [ ] Title
* [ ] Length
* [ ] File size
* [ ] Description
* [ ] Recording date
* [ ] Uploader
* [ ] Comments
* [ ] Likes
* [ ] Tags
* [ ] Categories
* [ ] Icon

## Open Graph Tags
* [ ] Clips
* [ ] Users
* [ ] [Rendered server-side](#ssr-tags)

## Server Storage
* [ ] Database
* [ ] Query API
* [ ] [Files converted](#file-conversion) to MP3
* [x] Files served via static URL
* [ ] Importing existing files to database

## User System
* [ ] Find clips by user
* [ ] Follow users
* [ ] Likes

## Simple Authentication
* [ ] Google OAuth
* [ ] [Pass-phrase](#pass-phrase-authentication)

## Theme
* [ ] Styling
* [ ] Logo
* [ ] Favicon

## Error Handling
* [ ] Server
* [ ] Client

***

### File Conversion
FFmpeg is used to convert all incoming files to MP3 if not already. The server generates/calculates ID, duration, file size, icon (if not provided) and waveform data.

### SSR Tags
This is necessary for metadata to show up when pages are scraped, e.g. when generating embed info in Discord.

### Waveform Generation
Data points collected from audio data are drawn to SVG or an HTML canvas on client.

### Pass-phrase Authentication
Audigo was created primarily for my friends to use without the limitations that a large public-facing site would require. Authentication must exist to allow generous limitations, but be simple enough for my friends to gain easy access compared to a random visitor. Other than OAuth via Google, I will try a pass-phrase system that simply requires entering a short keyword or phrase that I will share privately with my friends. It's basically a VIP backstage pass.