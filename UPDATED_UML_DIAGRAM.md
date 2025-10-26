# UML Sınıf Diyagramı - Freelancer Platformu (Güncellenmiş)

```mermaid
classDiagram
    class BaseEntity {
        <<abstract>>
        +Integer id
        +LocalDateTime createdAt
        +LocalDateTime updatedAt
        +Boolean isActive
        +Integer createdBy
        +LocalDateTime deletedAt
        +softDelete()
        +restore()
        +isDeleted()
    }

    class User {
        +String name
        +String email
        +String password
        +UserRole role
        +String bio
        +List~String~ skills
        +String profileImage
        +Float ratingAverage
        +Integer totalReviews
        +String location
        +Boolean isVerified
        +BigDecimal balance
        +recalcRating(rating)
        +updateProfile(name, bio, location)
    }

    class Project {
        +String title
        +String description
        +BigDecimal budgetMin
        +BigDecimal budgetMax
        +LocalDate deadline
        +ProjectStatus status
        +Integer views
        +Integer employerId
        +Integer freelancerId
        +Integer acceptedBidId
        +Integer categoryId
        +Integer paymentMethodId
        +assignFreelancer(freelancerId, bidId)
        +updateStatus(status)
        +incrementViews()
    }

    class Category {
        +String name
        +String description
    }

    class Bid {
        +Integer projectId
        +Integer freelancerId
        +BigDecimal price
        +Integer durationDays
        +String coverLetter
        +BidStatus status
        +accept()
        +reject()
        +withdraw()
        +isActive()
    }

    class ProjectTask {
        +Integer projectId
        +Integer assignedTo
        +String title
        +String description
        +TaskStatus status
        +Integer priority
        +LocalDateTime dueDate
        +LocalDateTime completedDate
        +assignTask(userId)
        +updateStatus(status)
        +completeTask()
    }

    class PaymentMethod {
        +String name
        +String description
        +PaymentMethodType type
        +Boolean isActive
        +BigDecimal feePercentage
    }

    class MilestonePayment {
        +Integer taskId
        +String milestoneName
        +String description
        +BigDecimal amount
        +MilestoneStatus status
        +Integer sequence
        +LocalDateTime dueDate
        +LocalDateTime completedDate
        +String completionNote
        +markCompleted(note)
        +requestPayment()
        +cancel()
    }

    class Transaction {
        +Integer projectId
        +Integer milestonePaymentId
        +Integer payerId
        +Integer receiverId
        +BigDecimal amount
        +Status status
        +LocalDateTime paymentDate
        +TransactionType transactionType
        +String transactionRef
        +markCompleted()
        +markFailed()
        +processRefund()
    }

    class Message {
        +Integer senderId
        +Integer receiverId
        +Integer projectId
        +String content
        +LocalDateTime dateSent
        +Boolean isRead
        +sendMessage(senderId, receiverId, content)
        +markRead()
        +markUnread()
    }

    class Review {
        +Integer projectId
        +Integer fromUserId
        +Integer toUserId
        +Integer rating
        +String comment
        +LocalDateTime dateGiven
        +addReview(rating, comment)
        +updateReview(rating, comment)
    }

    class Notification {
        +Integer userId
        +String title
        +String message
        +Boolean isRead
        +LocalDateTime sentAt
        +sendNotification(userId, title, message)
        +markRead()
        +markUnread()
    }

    class Attachment {
        +Integer projectId
        +Integer messageId
        +String filePath
        +String fileType
        +String fileName
        +LocalDateTime uploadedAt
        +uploadFile(projectId, messageId, fileName, filePath, fileType)
    }

    class AuditLog {
        +Integer adminId
        +String actionType
        +String entityType
        +Integer entityId
        +String details
        +LocalDateTime actionDate
        +log(adminId, actionType, entityType, entityId, details)
    }

    class AdminService {
        +deactivateUser()
        +viewSystemStats()
        +manageCategories()
    }

    %% ENUMS
    class UserRole {
        <<enumeration>>
        ADMIN
        EMPLOYER
        FREELANCER
    }

    class ProjectStatus {
        <<enumeration>>
        OPEN
        CLOSED
        CANCELLED
        IN_PROGRESS
    }

    class BidStatus {
        <<enumeration>>
        PENDING
        ACCEPTED
        REJECTED
        WITHDRAWN
    }

    class TaskStatus {
        <<enumeration>>
        PENDING
        IN_PROGRESS
        COMPLETED
        CANCELLED
    }

    class MilestoneStatus {
        <<enumeration>>
        PENDING
        IN_PROGRESS
        COMPLETED
        PAID
        CANCELLED
    }

    class PaymentMethodType {
        <<enumeration>>
        CREDIT_CARD
        DEBIT_CARD
        BANK_TRANSFER
        PAYPAL
        STRIPE
        WIRE_TRANSFER
        OTHER
    }

    class TransactionStatus {
        <<enumeration>>
        PENDING
        COMPLETED
        FAILED
        REFUNDED
    }

    class TransactionType {
        <<enumeration>>
        PAYMENT
        REFUND
        COMMISSION
    }

    %% INHERITANCE
    BaseEntity <|-- User
    BaseEntity <|-- Project
    BaseEntity <|-- Category
    BaseEntity <|-- Bid
    BaseEntity <|-- ProjectTask
    BaseEntity <|-- PaymentMethod
    BaseEntity <|-- MilestonePayment
    BaseEntity <|-- Transaction
    BaseEntity <|-- Message
    BaseEntity <|-- Review
    BaseEntity <|-- Notification
    BaseEntity <|-- Attachment
    BaseEntity <|-- AuditLog

    %% ENTITY - ENUM RELATIONSHIPS
    User --> UserRole : uses
    Project --> ProjectStatus : uses
    Bid --> BidStatus : uses
    ProjectTask --> TaskStatus : uses
    MilestonePayment --> MilestoneStatus : uses
    PaymentMethod --> PaymentMethodType : uses
    Transaction --> TransactionStatus : uses
    Transaction --> TransactionType : uses

    %% RELATIONSHIPS (Note: Currently using Integer FK, not JPA relationships)
    User "1" --> "*" Project : "has projects (employerId)"
    User "1" --> "*" Bid : "places bids (freelancerId)"
    User "1" --> "*" ProjectTask : "assigned to (assignedTo)"
    User "1" --> "*" Transaction : "as payer (payerId)"
    User "1" --> "*" Transaction : "as receiver (receiverId)"
    User "1" --> "*" Message : "sends (senderId)"
    User "1" --> "*" Message : "receives (receiverId)"
    User "1" --> "*" Review : "gives (fromUserId)"
    User "1" --> "*" Review : "receives (toUserId)"
    User "1" --> "*" Notification : "receives (userId)"
    User "1" --> "*" AuditLog : "logged by (adminId)"
    
    Project "1" --> "*" Bid : "has bids (projectId)"
    Project "1" --> "*" ProjectTask : "has tasks (projectId)"
    Project "1" --> "*" Message : "has messages (projectId)"
    Project "1" --> "*" Review : "has reviews (projectId)"
    Project "1" --> "*" Attachment : "has files (projectId)"
    Project "1" --> "*" Transaction : "has transactions (projectId)"
    Project "1" --> "1" Category : "belongs to (categoryId)"
    Project "1" --> "1" PaymentMethod : "uses (paymentMethodId)"
    Project "0..1" --> "1" Bid : "accepted bid (acceptedBidId)"
    
    Bid "1" --> "*" MilestonePayment : "can have milestones"
    
    ProjectTask "1" --> "*" MilestonePayment : "has milestones (taskId)"
    ProjectTask "1" --> "1" User : "assigned to (assignedTo)"
    
    MilestonePayment "1" --> "*" Transaction : "generates (milestonePaymentId)"
    
    Message "1" --> "*" Attachment : "has attachments (messageId)"
    
    AdminService ..> User
    AdminService ..> Project
    AdminService ..> Category
```

## Önemli Değişiklikler (Önceki UML'den Farklılar)

### ✅ Eklenen Özellikler:
1. **BaseEntity metodları:** `softDelete()`, `restore()`, `isDeleted()`
2. **User.skills:** String'den `List<String>`'e dönüştü
3. **Project.attachment:** Kaldırıldı (Attachment entity kullanılıyor)
4. **Transaction.transactionRef:** Eklendi (unique)
5. **MilestonePayment.projectId:** Kaldırıldı (sadece task-based)
6. **Business Logic Metodları:** Tüm entity'lere eklendi

### ✅ Yeni Enum'lar:
- `TaskStatus`
- `MilestoneStatus`
- `PaymentMethodType`
- `TransactionStatus` (Transaction içinde)
- `TransactionType` (Transaction içinde)

### ⚠️ Not:
JPA İlişkileri şu an Integer FK'ler olarak tutuluyor. İleride entity referanslarına dönüştürülebilir:

```java
// Şu an:
private Integer employerId;

// İleride:
@ManyToOne
@JoinColumn(name = "employer_id")
private User employer;
```

## Validation Annotations (UML'de gösterilmemiş)

Tüm entity'lerde şu validation'lar var:
- `@NotNull` - Zorunlu alanlar
- `@Size(min, max)` - String uzunluk kontrolü
- `@Email` - Email formatı
- `@DecimalMin("0.0")` - Minimum değer
- `@Min(1)` `@Max(5)` - Rating aralığı
- `@Column(nullable = false, unique = true)` - Unique constraint

## İlişki Notları

### Bire Bir İlişkiler:
- Project → Category (bir proje bir kategoriye ait)
- Project → PaymentMethod (bir proje bir ödeme yöntemi kullanır)
- ProjectTask → User (bir task bir kullanıcıya atanır)
- MilestonePayment → Transaction (her milestone bir transaction oluşturabilir)

### Bire Çok İlişkiler:
- User → Projects (bir kullanıcı birden fazla proje oluşturabilir)
- User → Bids (bir kullanıcı birden fazla teklif yapabilir)
- Project → Bids (bir projeye birden fazla teklif verilebilir)
- Project → Tasks (bir projede birden fazla task olabilir)
- Project → Messages (bir projeye birden fazla mesaj gönderilebilir)

### Çoka Çok İlişkiler:
- User ↔ Reviews (bir kullanıcı birden fazla review alabilir/verebilir)

