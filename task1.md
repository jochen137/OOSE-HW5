1. You are implementing this User Story; what classes will be in your "model" UML class diagram? (Only name the classes.)
- User
- Professor
- Student
- Course
- Announcement
- Feed
- FeedItem
- Notification


2. The software system is implemented according to the Client-Server Architecture. To show your understanding of this architecture, describe how the above-stated User Story carries out through the interaction between different entities (user, client, server, database, ...) .
    1. User (Professor) → Client (Web/App):
        - Professor composes an announcement in the UI and hits “Post.”
    2. Client → Server:
        - Client sends POST /courses/{courseId}/announcements with the announcement data and auth token.
    3. Server:
        - Validates token; confirms the professor teaches {courseId}.
        - Creates an Announcement object; saves it to the DB.
        - Creates FeedItem entries (or an event) for all Students with an Enrollment in that Course.
        - Enqueues Notifications (e.g., push/email) as needed.
    4. Server → Database:
        - Persists rows in Announcements, FeedItems (and possibly Notifications).
        - (Or computes the feed on read: GET /feed joins Announcements by the user’s Enrollments.)
    5. Server → Clients (Students):
        - Push: via WebSocket/Server-Sent Events, a “new-announcement” message is pushed to online students.
        - Pull: students’ apps later call GET /feed and receive the new FeedItem.
    6. Client (Student) → User (Student):
        - The student’s feed updates to show the Announcement.


3. Based on the above-stated User Story (and your general understanding of how a Piazza-like system works), what design pattern(s) [among those we covered in lecture/readings] would be primed for application here. Name only one and elaborate (briefly) on the underlying problem and the proposed solution by the pattern (relate that to how the pattern fits here)

Observer
- Underlying problem: When a professor posts an announcement, all enrolled students should see it on their feeds without tight coupling between the poster and every student client/feed. We need a way to notify many dependents when a subject changes.

- Solution: Treat Course or AnnouncementService as the Subject (Publisher). Student feeds/Notification endpoints act as Observers (Subscribers). When a new Announcement is added, the subject notifies all observers. Can either have Observers as feed updaters/notification dispatchers registered with the subject, or the server publishes an “AnnouncementCreated” event to a message bus. Feed/notification services subscribe and update FeedItems or send Notifications.

- This decouples announcement creation from delivery mechanics, scales to many students/courses, and supports multiple downstream reactions (feed update, email, push) without changing the posting logic.