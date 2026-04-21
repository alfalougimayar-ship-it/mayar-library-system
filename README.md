# Library Management System - Microservices

## Book Service (Port: 8081)

```java
@RestController
@RequestMapping("/api/books")
public class BookController {
    @PostMapping("/check-availability")
    public AvailabilityResponse checkAvailability(@RequestBody Map<String, String> request) {
        String bookId = request.get("bookId");
        return bookService.checkAvailability(bookId);
    }
}
