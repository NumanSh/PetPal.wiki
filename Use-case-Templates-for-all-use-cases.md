Use Case: Book a Pet Sitter
-------------------------------

*   **Name**: Book a Pet Sitter \[UC-001\]
    
*   **Brief Description**: This use case allows a Pet Owner to search for and book a Service Provider (sitter/walker) for a specific date range.
    
*   **Actors**: Pet Owner, Service Provider
    
*   **Preconditions**: The Pet Owner is logged in and has a valid payment method linked.
    
*   **Basic Flow**:
    
    1.  The Owner searches for sitters by location and date.
        
    2.  The System displays a list of available, verified providers.
        
    3.  The Owner selects a provider and clicks "Request Booking".
        
    4.  The System sends a notification to the Provider.
        
    5.  The Provider accepts the request.
        
    6.  The System charges the Owner and holds funds in Escrow.
        
    7.  The System confirms the booking status as "Scheduled".
        
*   **Alternate Flows**:
    
    *   If the Provider declines, the System notifies the Owner and suggests similar providers.
        
*   **Exception Flows**:
    
    *   If payment fails, the System prompts the Owner to update card details.
        
*   **Post Conditions**: Booking is confirmed, chat is enabled, and funds are held securely.
    

2\. Use Case: Report Found Pet (AI Match)
-----------------------------------------

*   **Name**: Report Found Pet \[UC-002\]
    
*   **Brief Description**: This use case enables a user to upload a photo of a found animal, which the AI analyzes to find a match in the "Lost" database.
    
*   **Actors**: Finder (User), AI System
    
*   **Preconditions**: User has allowed camera/gallery access.
    
*   **Basic Flow**:
    
    1.  The User takes or uploads a photo of the found pet.
        
    2.  The User enters location details and basic description.
        
    3.  The System (AI) analyzes the image vector.
        
    4.  The System compares the image against the "Lost Pet" database.
        
    5.  The System displays potential matches with a confidence score.
        
    6.  The User confirms a match or posts a new "Found" report.
        
*   **Alternate Flows**:
    
    *   If no match is found, the System creates a public marker on the Discovery Map.
        
*   **Exception Flows**:
    
    *   If the image is blurry/unclear, the System requests a new photo.
        
*   **Post Conditions**: The Owner of the lost pet is notified, or a new Found Report is created.
    

3\. Use Case: Add Medical Record
--------------------------------

*   **Name**: Add Medical Record \[UC-003\]
    
*   **Brief Description**: Allows the Owner to upload digital health records (vaccinations, prescriptions) for safe storage.
    
*   **Actors**: Pet Owner
    
*   **Preconditions**: A Pet Profile must exist.
    
*   **Basic Flow**:
    
    1.  The Owner navigates to the Pet Health section.
        
    2.  The Owner selects "Add Record" and chooses the type (e.g., Vaccine).
        
    3.  The Owner inputs the Vet's name and expiration date.
        
    4.  The Owner uploads a PDF or Image of the document.
        
    5.  The System encrypts and stores the file.
        
    6.  The System sets a reminder for the next due date.
        
*   **Alternate Flows**:
    
    *   If the user skips the file upload, the System saves it as a text-only note.
        
*   **Exception Flows**:
    
    *   If the file format is unsupported, the System rejects the upload.
        
*   **Post Conditions**: The medical record is securely stored and viewable by authorized users.
    

4\. Use Case: Submit Provider Review
------------------------------------

*   **Name**: Submit Provider Review \[UC-004\]
    
*   **Brief Description**: Allows an Owner to rate and review a Sitter after a service is completed.
    
*   **Actors**: Pet Owner
    
*   **Preconditions**: A Booking must have the status "Completed".
    
*   **Basic Flow**:
    
    1.  The System prompts the Owner to rate the recent service.
        
    2.  The Owner selects a star rating (1-5).
        
    3.  The Owner writes a text review.
        
    4.  The Owner submits the review.
        
    5.  The System updates the Provider's average rating.
        
*   **Alternate Flows**:
    
    *   If the Owner dismisses the prompt, the System saves it in "Pending Reviews".
        
*   **Exception Flows**:
    
    *   If the review contains profanity, the System blocks submission.
        
*   **Post Conditions**: Review is public on the Provider's profile.
    

5\. Use Case: Filter Nearby Stores
----------------------------------

*   **Name**: Filter Nearby Stores \[UC-005\]
    
*   **Brief Description**: Enables users to find pet-related businesses (Stores, Vets, Parks) on a map based on their current location.
    
*   **Actors**: Pet Owner
    
*   **Preconditions**: GPS Location services are enabled.
    
*   **Basic Flow**:
    
    1.  The User opens the Discovery Map.
        
    2.  The User selects a filter category (e.g., "Pet Stores").
        
    3.  The System queries the database for entities within a 5km radius.
        
    4.  The System renders pins on the map.
        
    5.  The User clicks a pin to view details.
        
*   **Alternate Flows**:
    
    *   If no stores are found, the System suggests increasing the search radius.
        
*   **Exception Flows**:
    
    *   If GPS is disabled, the System asks for manual Zip Code entry.
        
*   **Post Conditions**: User is presented with a list of local amenities.
    

6\. Use Case: Chat with Provider
--------------------------------

*   **Name**: Chat with Provider \[UC-006\]
    
*   **Brief Description**: Facilitates secure real-time messaging between the Owner and the Sitter regarding an active booking.
    
*   **Actors**: Pet Owner, Service Provider
    
*   **Preconditions**: An active or pending Booking exists.
    
*   **Basic Flow**:
    
    1.  The User opens the Messages tab.
        
    2.  The User selects the conversation thread.
        
    3.  The User sends a text or photo (e.g., "Dog is eating now").
        
    4.  The System delivers the message via WebSocket.
        
    5.  The Recipient receives a push notification.
        
*   **Alternate Flows**:
    
    *   If the recipient is offline, the message is queued and delivered later.
        
*   **Exception Flows**:
    
    *   If the booking is cancelled, the chat becomes read-only.
        
*   **Post Conditions**: Message history is updated in the database.
    

7\. Use Case: Publish Store Item
--------------------------------

*   **Name**: Publish Store Item \[UC-007\]
    
*   **Brief Description**: Allows a verified Vendor to list a product for sale in the Marketplace.
    
*   **Actors**: Store Vendor
    
*   **Preconditions**: User has a "Vendor" role.
    
*   **Basic Flow**:
    
    1.  The Vendor navigates to the "My Store" dashboard.
        
    2.  The Vendor clicks "Add Product".
        
    3.  The Vendor enters Name, Price, Description, and Stock Quantity.
        
    4.  The Vendor uploads a product image.
        
    5.  The Vendor clicks "Publish".
        
    6.  The System validates and lists the item live.
        
*   **Alternate Flows**:
    
    *   If the Vendor saves as draft, the item is stored but not visible to buyers.
        
*   **Exception Flows**:
    
    *   If the image size is too large, the System requests a smaller file.
        
*   **Post Conditions**: The product is visible in the Marketplace search results.
    

8\. Use Case: Purchase Item
---------------------------

*   **Name**: Purchase Item \[UC-008\]
    
*   **Brief Description**: Enables a Pet Owner to buy products from the Marketplace using the in-app wallet or credit card.
    
*   **Actors**: Pet Owner
    
*   **Preconditions**: Items are in the Cart.
    
*   **Basic Flow**:
    
    1.  The User reviews their Shopping Cart.
        
    2.  The User clicks "Checkout".
        
    3.  The User confirms shipping address and payment method.
        
    4.  The System processes the transaction.
        
    5.  The System generates an Order ID and notifies the Vendor.
        
*   **Alternate Flows**:
    
    *   If a coupon code is applied, the System updates the total price.
        
*   **Exception Flows**:
    
    *   If an item goes out of stock during checkout, the System alerts the user.
        
*   **Post Conditions**: Order is created with status "Paid".
    

9\. Use Case: Manage Availability
---------------------------------

*   **Name**: Manage Availability \[UC-009\]
    
*   **Brief Description**: Allows Service Providers to block off dates on their calendar to prevent unwanted booking requests.
    
*   **Actors**: Service Provider
    
*   **Preconditions**: Provider is logged in.
    
*   **Basic Flow**:
    
    1.  The Provider opens the Calendar view.
        
    2.  The Provider taps specific dates.
        
    3.  The Provider selects "Mark as Unavailable".
        
    4.  The System updates the index.
        
    5.  The System confirms the calendar update.
        
*   **Alternate Flows**:
    
    *   If the Provider marks "Available", the dates become bookable again.
        
*   **Exception Flows**:
    
    *   If the Provider tries to block dates with existing bookings, the System shows an error.
        
*   **Post Conditions**: The Provider will not appear in search results for those specific dates.
    

10\. Use Case: ID Verification (KYC)
------------------------------------

*   **Name**: ID Verification \[UC-010\]
    
*   **Brief Description**: Users upload government ID to earn a "Verified" badge, increasing trust.
    
*   **Actors**: User, Admin/AI
    
*   **Preconditions**: User profile is created.
    
*   **Basic Flow**:
    
    1.  The User navigates to "Trust & Safety".
        
    2.  The User uploads a photo of their Driver's License/Passport.
        
    3.  The System (AI) scans the ID for authenticity.
        
    4.  The System matches the ID name with the Profile name.
        
    5.  The System approves the verification.
        
*   **Alternate Flows**:
    
    *   If AI is unsure, the request is flagged for manual Admin review.
        
*   **Exception Flows**:
    
    *   If the ID is expired, the System rejects it.
        
*   **Post Conditions**: User profile displays a "Verified" checkmark.
    

11\. Use Case: Withdraw Earnings
--------------------------------

*   **Name**: Withdraw Earnings \[UC-011\]
    
*   **Brief Description**: Allows Providers and Vendors to transfer their earnings from the app to their external bank account.
    
*   **Actors**: Provider / Vendor
    
*   **Preconditions**: Wallet balance is positive (> $0).
    
*   **Basic Flow**:
    
    1.  The User opens the Wallet dashboard.
        
    2.  The User views "Available Balance".
        
    3.  The User clicks "Withdraw Funds".
        
    4.  The System initiates a Stripe Connect transfer.
        
    5.  The System deducts the amount from the internal wallet.
        
*   **Alternate Flows**:
    
    *   If the User sets up "Auto-Withdrawal", the System processes it weekly.
        
*   **Exception Flows**:
    
    *   If the bank account is invalid, the transfer fails and funds return to the wallet.
        
*   **Post Conditions**: Funds are initiated for transfer; Wallet balance decreases.
    

12\. Use Case: Organize Playdate
--------------------------------

*   **Name**: Organize Playdate \[UC-012\]
    
*   **Brief Description**: Allows Owners to find other pets nearby for social interaction.
    
*   **Actors**: Pet Owner
    
*   **Preconditions**: "Social Mode" is enabled in settings.
    
*   **Basic Flow**:
    
    1.  The User browses profiles of nearby pets.
        
    2.  The User "Likes" or sends a "Play Request" to another pet.
        
    3.  The other Owner accepts the request.
        
    4.  The System opens a chat to coordinate a meet-up.
        
*   **Alternate Flows**:
    
    *   If the User blocks a profile, they will not see each other again.
        
*   **Exception Flows**:
    
    *   If the user is under age (if applicable), the feature is locked.
        
*   **Post Conditions**: A match is created between two users.
    

13\. Use Case: Video Vet Consultation
-------------------------------------

*   **Name**: Video Vet Consultation \[UC-013\]
    
*   **Brief Description**: Enables remote health consultations via video call.
    
*   **Actors**: Pet Owner, Veterinarian
    
*   **Preconditions**: User has paid the consultation fee.
    
*   **Basic Flow**:
    
    1.  The User requests a consultation.
        
    2.  The System connects the User to an available Vet.
        
    3.  The System launches a secure WebRTC video room.
        
    4.  The User and Vet discuss symptoms.
        
    5.  The Call ends and the Vet adds notes to the Pet's record.
        
*   **Alternate Flows**:
    
    *   If no Vet is available, the User enters a waiting queue.
        
*   **Exception Flows**:
    
    *   If the connection drops, the System attempts to reconnect automatically.
        
*   **Post Conditions**: Consultation is logged in Medical History.
    

14\. Use Case: Broadcast SOS Alert
----------------------------------

*   **Name**: Broadcast SOS Alert \[UC-014\]
    
*   **Brief Description**: A safety feature that broadcasts the user's live location to nearby users in an emergency.
    
*   **Actors**: User (Owner/Walker)
    
*   **Preconditions**: GPS is enabled.
    
*   **Basic Flow**:
    
    1.  The User long-presses the SOS button for 3 seconds.
        
    2.  The System captures the current GPS coordinates.
        
    3.  The System sends a high-priority push notification to all users within 2km.
        
    4.  The System notifies the User's emergency contacts via SMS.
        
*   **Alternate Flows**:
    
    *   If the User marks "Safe", the alert is cancelled.
        
*   **Exception Flows**:
    
    *   If no network is available, the System queues the alert for the next connection.
        
*   **Post Conditions**: Nearby community is alerted; Emergency contacts notified.