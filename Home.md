# Casio 676 fork
This fork has been created to simulate Casio 676 movement functionality, which can be found e.g. in the fantastic Casio DBC-610 wristwatch. I am also planning to extend the original functionality by:
 * Adding multiple daily alarms (considering day of week too)
 * Synchronization of telememo & schedules
 * Improving calculator functions (based on the very rare Casio CFX-400)
 * Etc... Other ideas are very welcome

The project is still in experimental state, only the main screens have been created without any useful content.

Implementation details:
 * Functions have been added to a separate tile.
 * Side buttons (A, C, L, B) have been implemented as hidden buttons, overlaying the dot matrix & 7-segment screen.

Resources:
 * English manual: https://www.manualslib.com/download/358531/Casio-Qw-676.html
 * Turkish manual: https://www.garantilisaattamiri.com/casio-kullanma-kilavuzu/676.pdf
 * Japanese manual: https://support.casio.jp/storage/pdf/002/qw676.pdf
 * Useful YouTube video: https://www.youtube.com/watch?v=gcX8Y3tsesw
 * 7-segment font: https://torinak.com/font/7-segment

Note: I do not own this watch, and therefore, there might be inaccuracies in the implementation. If you have one, it is very welcome to provide answers to the following questions:
 * A detailed demo is needed for calculator operation (e.g. how the constant functionality works, etc.)
 * How does the division symbol in calculator look like: '/' or '÷'?
 * Symbol alignment in dot-matrix part if the symbol does not occupy full 5 pixel width (e.g. '.', '?', etc.).
 * Are -1, -2, -11 time zones displayed as ---?
 * What symbols can be displayed in the top right corner? Known ones: 
     * Hourly time signal (represented by a bell)
     * Daily alarm (represented by bars)
     * Secret data area (represented by a key) 
