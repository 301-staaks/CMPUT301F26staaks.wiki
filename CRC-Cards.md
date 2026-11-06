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

| Class: ReservationRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Contain a list of all reservations (past and presence) | • Entrant |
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
| 2. Register a new user when a new device opens the app and creates an account | |
| 3. Allow admins to delete any Entrant or Owner (not other Admins) | |

| Class: Rating | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Represent a rating for a campsite. | • Campsite |

| Class: RatingRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store a list of all ratings for all Campsites | |

| Class: Lottery | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store information related to a campsite lottery | • Campsite |
| 2. Maintain a status of open or closed. | |

| Class: LotteryRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store a list of all lotteries. | • Lottery |
| 2. Allow addition and deletion of lotteries | • FirebaseFirestore |

| Class: Notification | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store information related to a notification. | • User |
| 2. Be sent from one user to another |  |

| Class: NotificationRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store a list of all notifications. | • Notification |
| 2. Allow creation of new notifications | • FirebaseFirestore |

| Class: Conversation | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Have two participants of the conversation. | • User |
| 2. Allow both participants to send messages. | |
| 3. Display past messages in the conversation. | • MessageRepository |
| 4. Send notifications on message send. | • NotificationRepository |

| Class: ConversationRepository | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Store a list of all conversations | • Conversation |
| 2. Allow creation of new conversations | • FirebaseFirestore |

| Class: WaitlistEntry | |
| :--- | :--- |
| **Superclass:** None | **Subclasses:** None |
| **Responsibilities** | **Collaborators** |
| 1. Represent an Entrant joining a waitlist for a lottery. | • Entrant |
|  | • Lottery |










