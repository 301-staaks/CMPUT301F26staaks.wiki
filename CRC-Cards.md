Here are our CRC cards based on the most important anticipated classes for the project
<img width="658" height="338" alt="image" src="https://github.com/user-attachments/assets/fdfcc855-0a26-46a6-bc04-3ad954a5cccc" />
<img width="650" height="476" alt="image" src="https://github.com/user-attachments/assets/2931eafa-8b17-422d-afaa-8070a5503e48" />
<img width="652" height="318" alt="image" src="https://github.com/user-attachments/assets/d5f1b6d9-7909-4a71-877d-ca210dc8c0e4" />
<img width="674" height="346" alt="image" src="https://github.com/user-attachments/assets/13ccd52c-5e76-4d30-b25b-bab0dd8d7042" />
<img width="654" height="324" alt="image" src="https://github.com/user-attachments/assets/a2f80b69-9403-4e7d-b75f-92d14a1202ad" />
<img width="656" height="328" alt="image" src="https://github.com/user-attachments/assets/a9f18c85-7abd-493d-b32a-43a6b66e6a93" />
<img width="680" height="334" alt="image" src="https://github.com/user-attachments/assets/c5c15a70-7fa1-4f4b-a8d1-31f8dcaf3c84" />

| Class: Campsite | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain necessary information to represent a campsite. | • CampsiteImage |
| 2. Have methods to update contained information. |  |

| Class: CampsiteRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain an updated list of all Campsites stored in Firebase DB. | • FirebaseFirestore  |
| 2. Allow addition and deletion of Campsites. | • Campsite |
| 3. Have methods to return a list of all Campsites or Campsites associated with a particular Owner. |  |

| Class: CampsiteImage | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain information needed to represent an image. | |

| Class: CampsiteImageRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain a list of all uploaded images. | • CampsiteImage |
| 2. Allow owners to upload campsite images | • FirebaseFirestore |
| 3. Allow admins to delete campsite images | |
| 4. Allow any user to set a profile picture | |

| Class: Reservation | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain information related to a Campsite Reservation. | • Entrant |
| | • Campsite |

| Class: User | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** Entrant, Owner, Admin |
| **Responsibilities** | **Collaborators** |
| 1. Represent a User. | • UserType |
| 2. Allow creation/login based on device ID. | • CampsiteImage |
| 3. Allow communication with other users through a Conversation. | • Conversation |
| 4. Be able to send new messages as part of a Conversation | • Message |

| Class: Entrant | |
| :--- | :--- |
| **Superclass:** User | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Represent an Entrant. | |
| 2. Be able to view Campsites | • CampsiteRepository |
| 3. Be able to register for Campsite Lotteries. | • WaitlistEntry |
| 4. Be able to rate Campsites that have been previously rented. | • RatingRepository |
| 5. Be able to view current and past reservations. | • ReservationRepository |
| 6. Be able to cancel upcoming reservations. | |
| 7. Be able to select Campsite and rental period upon winning a lottery. | • Lottery |

| Class: Owner | |
| :--- | :--- |
| **Superclass:** User | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Represent an Owner. | |
| 2. Be able to register new campsites and edit existing ones. | • CampsiteRepository |
| 3. Be able to create new lotteries and add campsites to them. | • LotteryRepository |
| 3. Be able to send notifications to a user or selected user group of users | • Notification |

| Class: Admin | |
| :--- | :--- |
| **Superclass:** User | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Represent an Admin. | |
| 2. Be able to view a list of all registered Users and delete any. | • UserRepository |
| 3. Be able to view a list of all registered Campsites and delete any. | • CampsiteRepository |
| 4. Be able to view a list of all uploaded Images and delete any. | • ImageRepository |
| 5. Be able to view a list of all messages | • MessageRepository |
| 6. Be able to view a list of all notifications | • NotificationRepository |

| Class: UserRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store a list of all registered Users. | • User |







