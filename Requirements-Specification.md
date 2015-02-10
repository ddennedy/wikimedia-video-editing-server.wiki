# Specifications for Video Editing Server
ver. 24.09.2014

See also https://de.wikipedia.org/wiki/Wikipedia:WikiTV/Schnittserver/Specification

## The Centre for Digital Cultures
The [Centre for Digital Cultures (CDC)](http://cdc.leuphana.com/) of [Leuphana University Lüneburg](http://www.leuphana.de/) is
clustering research projects from media, culture and social science. The
research of the CDC is based in regional, national and international contexts
and transcends the boundaries between science, academia, art, industry,
activism and civil society. One of the current projects of the CDC is “Videos for
Wikipedia Articles” (VWA).

## The Project “Videos for Wikipedia Articles”
One of the most important knowledge sources on the Internet and the first
address for any kind of research is the Wikipedia. One of the most powerful and
popular media formats for knowledge transmission is moving images. The
possibilities to express oneself in video are by now just as wide-spread as in
text. Yet, in the Wikipedia there are barely any videos, and even in its media
repository Wikimedia Commons there are not as many as one would expect. In
the Wikipedia community there is the declared wish and there are a number of
initiatives to change this.

The project [Videos for Wikipedia Articles (VWA)](http://projekt-wikivideo.de/) wants to contribute to this
movement by enriching Wikipedia articles from the subject area of the “Digital
Society” by audiovisual means, spreading the knowledge about producing
videos and thereby inspiring people for video as a means of expression, for the
Wikipedia and for the digital society.

In addition to a competition and workshops, VWA develops infrastructure that
makes working with video easier, including teaching and learning materials and
the Video Editing Server tendered here.

The project VWA was initiated by the research project [“Public Service Media
2.0”](http://digitale-grundversorgung.de/) at the Centre for Digital Cultures of Leuphana University Lüneburg. VWA is
supported by [Wikimedia Germany](https://www.wikimedia.de/) within its Funding Programme Free
Knowledge (FFW) and funded by the German Ministry for Education and
Science in the framework of the [Science Year 2014 – The Digital Society](http://www.digital-ist.de/).

## The Video Editing Server
Distributed video production has to struggle with a number of bottlenecks:
* Wikimedia Commons permits uploading of video files only in the patent-
free formats WebM / VP8/VP9 and Ogg/Theora.
* Once produced and published on Wikimedia Commons, videos can not
be edited further or re-used by other users because those do not have
access to either raw footage or project files.
* Distributed volunteer video teams can hardly work together, because the
large data volume from common consumer cameras recording in HD and
soon 4K make exchanging files difficult.
* Also in editing video, common consumer PCs available to volunteer
producers quickly reach their limits due to large data volumes.
* Raw footage can currently only be archived de-centrally by the volunteer
producers themselves who continuously have to expand storage
capacity or delete material.
* The upload to Wikimedia Commons with regular browsers is limited to
100 MB (1 GB with chunked upload) which is too little for most videos.

A Video Editing Server based on the free, non-linear editing software [Kdenlive](http://www.kdenlive.org/) will solve or alleviate these problems:
* Raw footage will be archived on the Editing Server.
* Producers get smaller [proxy clips](https://userbase.kde.org/Kdenlive/Manual/Projects_and_Files/Clips#Proxy_clips) from the Editing Server that are fast to
download and easy to edit on standard consumer PCs.
* After editing, producers upload their video project files to the Server
which are then available for other producers.
* From the video project files and the archived raw footage, the Server
renders the final video and [cross-site uploads](https://www.mediawiki.org/wiki/API:Upload) it directly to Wikimedia
Commons. Thus the producers avoid the computationally intensive
rendering as well as the cumbersome process of uploading large files to
Wikimedia Commons.

## Use Cases / Workflow
### Production of a video
1. Shooting.
2. The user transfers the original footage from the camera and uploads it to
the Server. The web interface asks for metadata for every uploaded file.
3. The Server transcodes the files into proxy files. Those are then offered for
download by the web interface.
4. The user downloads these proxy files to her computer and edits them
with Kdenlive (offline). Kdenlive saves all operations (cuts, transitions,
titles, colour- and sound-corrections etc.) into an XML-based project file
(cf. Edit Decision List).
5. The user uploads the Kdenlive file to the Server. The Server validates all
referenced files, replaces the proxy clips with the locally stored raw
footage files. If necessary it prompts the user through the web interface
to upload missing resources.
6. When the Server has successfully validated and adjusted the Kdenlive
file, it renders the video project. The Kdenlive file and the proxy clips are
available for download to other users.
7. The Server finally transfers the finished video to Wikimedia Commons
from where it can be embedded in Wikipedia articles and other
webpages.

### Editing of a video produced on the video Server
1. The user enters the file name of a video on Wikimedia Commons into the
search window of the Editing Server.
2. The Editing Server finds the video project based on its metadata
(Kdenlive filename = filename of the rendered video) and displays the
project together with its download links:
  * Kdenlive file (uploader)
  * all proxy clips contained (name, length, metadata, uploader)
  * other files contained (if applicable, links to Wikimedia Commons)
  * link to rendered video on Wikimedia Commons
3. The user downloads all files, saves them locally in a project directory and
edits the project.
4. The user uploads the modified Kdenlive file under its old name to the
Editing Server.
5. The Editing Server creates a new version of the Kdenlive file. The old
version remains in place. It validates all referenced files, replaces the
proxy clips with the locally stored raw footage files. If necessary it
prompts the user to upload missing resources.
6. When the Server has successfully validated and adjusted the Kdenlive
file, it renders the video project.
7. The Server transfers the finished video to Wikimedia Commons that also
keeps the older versions.

### Re-use / remix
1. The user searches suitable video material for her project through the
Server's search engine. She enters search terms and possibly filenames
of videos found on Wikimedia Commons.
2. The Editing Server finds various files – video project and proxy clips –
based on metadata (file names and description).
3. The user downloads different proxy clips of various provenance and
projects and with them locally generates a new Kdenlive project.
4. After editing in Kdenlive the user uploads the new Kdenlive file to the
Server. The Server validates all referenced files and replaces the proxy
clips with the locally stored raw footage files. If necessary, it requests the
user to upload missing resources.
5. After the Server has successfully validated and adapted the Kdenlive file,
it renders the video project. The Kdenlive file and the proxy files remain
available for other users to download.
6. Finally, the Server transfers the finished video to Wikimedia Commons
from where it can be embedded into Wikipedia articles and other web-
sites.

The goal is that the Editing Server, once it has been developed and tested, will
be deployed at a suitable place in the Wikipedia universe (Wikimedia
Commons, Project WikiVideo or similar) for sustainable use and further
development. Therefore, the entire solution needs to be available as Free
Software, just as the existing components required in these specifications are
under an Open Source license.

The system will be developed in English. The user interface will later on be
translated to other languages in TranslateWiki.net.

## User Management
Upload of raw footage and Kdenlive files is available only for registered users.

Sign-on to the Editing Server takes place through [OAuth via Wikimedia-API](https://www.mediawiki.org/wiki/Help:OAuth) (an
example is [Commons Video Convert](https://tools.wmflabs.org/videoconvert/) by [User:ProlineServer](https://de.wikipedia.org/wiki/Benutzer:Prolineserver) on Wikimedia Tool
Labs). For protecting access data and tokens, the web interface is secured by
HTTPS.

Four roles and their permissions that are used in Wikipedia need to be
provided:
* Anonymous (non-registered user: search, view metadata, download proxy
clips and Kdenlive files),
* User (registered user: upload of raw footage and Kdenlive files, editing of
metadata, transfer of the finished videos to Wikimedia Commons),
* Administrators (deleting of files, blocking of the editing / upload
permission of users),
* Bureaucrat (assigning and deleting administrator or bureaucrat roles of
users).

## Editing Server
The upload takes place via HTTPS through the web interface. The [uploader of the Internet Archive](https://archive.org/upload/) will serve as excellent basis for this module. The uploader:
* shows a progress-bar and the current upload speed,
* works in all common browsers (Internet Explorer, Firefox, Chrome, Safari),
* works on all common operating systems (Windows, GNU/Linux, MacOSX, iOS, Android),
* permits uploading of the original files from the camera with a limit equal or larger than 4 GB,
* is interrupt-resistant (long timeouts, resume of interrupted uploads within one hour).

All formats that FFmpeg can process as well as Kdenlive project files (.Kdenlive,
XML) are allowed for upload. After upload, the Server checks the files for
compatibility by means of FFmpeg or its own Kdenlive Validator. Formats that
are not permissible are displayed to the user in the web interface and are
automatically deleted after 24 hours.

The new files and their metadata are registered in a database. Metadata and Kdenlive files are versioned.

## Metadata
Before upload, the user is asked to enter the following metadata for the file
about to be uploaded. The metadata can later be changed at any time by
registered users. Because changes are stored as new revisions, they can be
traced and, if need be, reversed.
* Title (255 characters)
* Description (1000 characters)
* Keywords (Ajax search for [Wikidata entries](https://www.wikidata.org/w/api.php) in the current language of the user interface, the [Q-IDs](https://meta.wikimedia.org/wiki/Wikidata/Notes/URI_scheme) are being stored)
* Author (255 characters, the field is pre-filled with the log-in name and can be changed)
* Date of the recording (pre-filled with the date in the metadata of the
camera files, otherwise with the upload data, Javascript date-picker)
* Language of the recording (ISO codes)
* License (default is the standard in Wikipedia: Creative Commons Attribution/Share Alike)
* Additional metadata: entry fields for key (255 characters) and value (255 characters), e.g. Wikipedia article for which this video is suggested / title of article.

The Server detects file format, size and length (HH:MM:SS / Frames) and stores them in the database.

## Transcoder
After successful validation of the uploads, the video files are entered into a
queue to be transcoded into proxy clips.

The Transcoder (max. four concurrent processes, not including rendering processes) converts the raw footage by means of FFmpeg into proxy clips of lower quality in the format WebM (VP9, Opus). Frame-rate and resolution are maintained.

## Searcher
Every page of the web interface displays a search form that searches in filenames, titles and descriptions. The search results page, both for simple and for detailed search, shows:
* Title (full-text search)
* Description (full-text search)
* Keywords (entry as Ajax search for Wikidata entries in the current language of the user interface, searching for the Q-IDs)
* Author (full-text search)
* Date of recording: from – to (Javascript date-picker)
* Language of the recording (ISO codes)
* License (default is the standard in Wikipedia: Creative Commons Attribution/Share Alike)

The search results page shows the results as a list. Kdenlive files (projects) and
video files are graphically differentiated. A click on a search result displays the
project- or file-view.

## Project-/File-View
Every file is displayed in the context of its associated files. In the header of
each file-view the metadata table is shown. Below follows a list of all associated
files:
* Kdenlive project files:
  * List of all resources contained in the Kdenlive file (see Validator)
  * Link to file-view and download of this file from the Editing Server or to the corresponding Wikimedia Commons file-page
  * Link to the rendered video file on Wikimedia Commons
  * Display of the change history / old revisions, giving date, time and user of the change
    * Changes of the metadata: link to a page where old and new version are shown, giving date and user of the change
    * Revision of the Kdenlive file: Link to old revision
* Video file:
  * List of all Kdenlive project files that use this file
  * Link to the project-view for the Kdenlive file
  * Link to the video file on Wikimedia Commons that was rendered from above Kdenlive file
  * Download of the proxy clips
  * Display of the change history / old revisions, giving date, time and user of he change as well as link to a page where old and new version are shown, giving date and user of the change

## User Page
Each user gets a user page that she can edit herself. At least 1000 characters
in plain text can be stored there. Furthermore, a list of the last 50 edits are
displayed in chronologically descending order. The corresponding project- / file-
views are linked-in.

This user page is linked-in wherever the user name is displayed.

A logged-in user is shown on each page of the web interface a link to her user
page as well as one for logging out.

## Last Changes
On each page of the web interface a link to “last changes” is placed that
displays a list of the last 100 change and uploads in chronologically descending
order. The corresponding project-/file-views are linked-in.

## Kdenlive Validator
The Kdenlive Validator takes care that newly uploaded Kdenlive project files
can be rendered on the Server. For this, the following checks and adaptations
of the Kdenlive file are necessary:
* Registration of all linked-in/referenced files (video files, title images, audio files etc.) and storage of references in the database (for project-/file-view).
  * Checking whether referenced files can be located on the Editing Server (proxy clips, raw footage) or on Wikimedia Commons.
  * Replacing proxy clips with path to original camera files.
  * Temporarily making available files from Wikimedia Commons, adjusting path in the Kdenlive file.
* In case of missing files, displaying an error message.
* When all files are present, entering the project into the rendering queue.

## Renderer
The Renderer, from the validated Kdenlive file, using the original camera files,
generates the final video file for Wikimedia Commons.

For rendering, melt, a self-contained command-line application
from MLT Framework, is available. MLT also uses FFmpeg for rendering.

The Server is running a maximum of four rendering processes, not including
transcoding processes.

Target format is WebM/VP9/Opus. Bit-rate/frame-rate follow the highest
quality level of the original camera files. Appropriate profiles can be taken from
the Firefogg converter.

A preview function allows to inspect the finished WebM file before it is
transferred to Wikimedia Commons. The transfer is done through cross-site
upload: The Editing Server passes the HTTPS URL of the finished video as well
as the metadata via MediaWiki-API to Wikimedia Commons. Wikimedia
Commons then downloads the file from the Editing Server and imports it. For
the metadata, the [specifications of the Wikimedia Commons Uploader](https://commons.wikimedia.org/w/index.php?title=Special:Upload&uselang=ownwork) apply.

If technically possible, the upload/crossload should be done using the user
account of the Wikimedia user who is logged in via Oauth, so that the upload to
Wikimedia-Commons is assigned to the correct user account (see again
Commons Video Convert by User:ProlineServer on Wikimedia Tool Labs).