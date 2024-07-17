Due to limitations of the Spotify Web API, the Vercel deployment of my client does not allow users to proceed past the login page. This wiki entry documents and displays how the client and server interact with each other, along with additional relevant information.

---

### Playlist Configuration Modal

<img width="840" alt="Screenshot 2024-07-17 at 11 47 51 AM" src="https://github.com/user-attachments/assets/579e9b2a-3bfd-4acf-a572-0d753e4679e4">

**Fig 1.1** - Modal for configuring the details of a new playlist (triggered when pressing the plus button on one of the albums).

---

### Backend Requests for Playlist Creation

<img width="840" alt="Screenshot 2024-07-17 at 11 48 36 AM" src="https://github.com/user-attachments/assets/916fe17d-62f9-4f69-b47a-aebc517e99ec">

**Fig 1.2** - Requests made to the Google Cloud server deployment after pressing the 'Create' button.

The screenshot above shows three requests made to the backend server when a user creates a new playlist on Spotify with the specified tempo range, title, and description. These requests are:

1. **playlist**:
   - Sends a JSON object containing the title, description, and a boolean indicating whether the playlist is public to the backend.
   - The backend returns the ID of the created Spotify playlist.

2. **addTracks**:
   - Uses the Spotify playlist ID from the `playlist` response payload.
   - Sends a JSON object containing the playlist ID and a list of the Spotify track IDs to the backend.
   - The backend returns a snapshot ID referencing the new state of the playlist, which can be used for versioning.

3. **createdPlaylist**:
   - Sends a JSON object containing the ID of the newly created Spotify playlist, and its max and min tempo to the backend.
   - This information is persisted in the user's document in the MongoDB database for future access and modification within TempoSync.

---

### Created Playlist

<img width="1680" alt="Screenshot 2024-07-17 at 11 49 39 AM" src="https://github.com/user-attachments/assets/ae6ddfb2-b502-451b-bea6-0b4ae70fa605">

**Fig 2** - The newly created playlist made by TempoSync.

---

### MongoDB Entry

<img width="1680" alt="Screenshot 2024-07-17 at 11 52 43 AM" src="https://github.com/user-attachments/assets/239be40a-8b47-41fc-83ac-34092c55eaa3">

**Fig 3** - The entry made in MongoDB as a result of the 'createdPlaylist' request.

---

### Google Cloud Logs

<img width="1680" alt="Screenshot 2024-07-17 at 11 55 19 AM" src="https://github.com/user-attachments/assets/f29b7c7b-6043-49f5-86f0-d3fcd333138f">

**Fig 4** - Logs created as a result of demoing the application, viewed in the Google Cloud console.

The screenshot above is proof that the Vercel deployment is communicating with an active Google Cloud deployment.

---