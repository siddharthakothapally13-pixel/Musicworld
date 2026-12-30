# Soundloom · Musicworld

A personal browser music studio. All audio processing, microphone capture and project storage run on your device. No dependencies, accounts, paid services or external samples.

## Start on Windows

Download the repository using **Code → Download ZIP** and extract it. Open the folder in VS Code, open Terminal and run:

    py -m http.server 8000 --bind 127.0.0.1

Open http://localhost:8000 in Chrome or Edge. You can also open index.html directly for basic composition. Use localhost or HTTPS for microphone permissions and consistent storage.

## First session

1. Press Space to hear Afterglow or choose Project → New project for empty tracks.
2. Select a coloured bar. Choose a note length and click cells in the piano roll to add or remove notes. Change octave to reach higher and lower notes. Copy → replaces the following bar on the selected track. Use Undo to recover edits.
3. Play notes with A W S E D F T G Y H U J K. These keys audition sounds. Enter notes with the grid. Use the drum track for six percussion sounds.
4. Use headphones. Record starts microphone capture at the selected bar or the current playback step. Press End take to add the recording. For backing music press Play first. Audio imports start at the selected bar. Trim and End use seconds. Start step counts sixteenth notes from zero.
5. Select a track to set level, pan, pitch in semitones, tone, echo, mute or solo. Restart playback to hear adjustments to an already playing audio clip. Tuner measures one sustained note at a time against A4 = 440 Hz.
6. Write lyrics and production notes in Lyrics. Project → Save project file downloads editable JSON including audio. Open file restores it. The browser autosaves one session per origin. Keep backups before changing projects or clearing site data.
7. Export WAV renders one pass of the arrangement with a 1.5 second tail, excluding the metronome. Output is 16-bit stereo PCM at 44.1 kHz.

## Scope

Up to 64 bars in 4/4, 45–220 BPM. Synthesized instruments, no plug-in hosting or sample libraries. Audio pitch changes also affect speed. The tuner provides feedback, without automatic vocal correction. Clips extending beyond the arrangement can be cut off. Recording latency and supported audio formats depend on your browser and device. Long takes and undo history can consume significant memory. Only open trusted project files.

The complete app is in index.html. The earlier planning document described a separate API and frontend. Neither is needed to run this version.
