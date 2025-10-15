# How to Prompt AI for Better Code - Complete Guide

## 1. Anatomy of a Good Prompt

### Formula for Effective Prompts
```
[Context] + [Specific Request] + [Requirements] + [Format] = Better Output
```

### Example Structure
```
I'm building a Laravel API for [purpose].
I need to create [what].
Requirements: [list requirements].
Please provide: [code/explanation/both].
Format: [how you want it structured].
```

---

## 2. Bad vs Good Prompts

### ❌ BAD Prompt
```
write me a product create function
```

**Problems:**
- Too vague
- No context
- No requirements
- No format specified
- AI guesses what you need

---

### ✅ GOOD Prompt
```
I'm building a Laravel REST API for an e-commerce platform. 
I need to create a product creation function that:
- Takes name, description, price, quantity, category_id
- Validates all inputs (name required, price > 0, quantity >= 0)
- Generates unique SKU automatically
- Returns JSON response with created product
- Handles errors gracefully with proper HTTP status codes

Please provide:
1. Form Request validation class
2. Service class with business logic
3. Repository class for database operations
4. Usage example in Controller

Use Laravel best practices and include comments.
```

**Why it's good:**
- Clear context (e-commerce API)
- Specific requirements listed
- Exact fields and validation rules
- Expected output format
- Multiple files/layers requested
- Best practices emphasized

---

## 3. Prompt Templates for Different Scenarios

### Template 1: Create a Function/Class

```
Context:
I'm working on a [Laravel/PHP] project for [purpose].

Request:
Create a [function/class/service] that does [specific action].

Requirements:
- Input: [list all inputs]
- Output: [expected output]
- Special handling: [error cases, edge cases]
- Must follow: [architecture pattern/best practice]

Please provide:
- [Code with comments]
- [Brief explanation]
- [Usage example]
```

### Template 2: Fix/Improve Existing Code

```
Current Code:
[paste your code]

Problem:
[describe what's wrong or needs improvement]

Requirements:
- Must: [constraints]
- Avoid: [things to avoid]
- Use: [patterns/libraries to use]

Please provide:
- Improved code
- Explanation of changes
- Before/after comparison
```

### Template 3: Explain Architecture Decision

```
Scenario:
I'm building [application type] with [tech stack].

Question:
Should I use [Option A] or [Option B] for [specific task]?

Context:
- Performance needs: [requirements]
- Scale: [estimated scale]
- Team size: [team expertise]

Please provide:
- Comparison table
- Pros and cons
- Recommendation with reasoning
- Implementation example for recommended option
```

### Template 4: Implement Entire Feature

```
Feature:
I need to implement [feature name] in my Laravel app.

Requirements:
- User can [action 1]
- System should [action 2]
- Validation: [rules]
- Database: [tables/relationships needed]
- API response: [expected JSON structure]

Please provide:
1. Database migration
2. Model with relationships
3. Form Request validation
4. Service with business logic
5. Repository layer
6. Controller with endpoints
7. Routes
8. Usage examples
```

---

## 4. Specific Prompting Techniques

### Technique 1: Specify Detail Level

**For Beginners:**
```
Explain how to create a product with detailed comments 
explaining EVERY line of code in simple terms.
```

**For Intermediate:**
```
Create a product creation with standard Laravel patterns.
Include brief inline comments for complex logic.
```

**For Advanced:**
```
Implement with optimization for high-traffic scenarios.
Include caching, queue jobs, and event listeners.
Use advanced Laravel patterns.
```

---

### Technique 2: Specify Architecture

```
I need a product creation API following:
- Clean Architecture principles
- Repository pattern for data access
- Service layer for business logic
- Form Requests for validation
- Policy-based authorization
- Event-driven updates
- Job queue for async tasks

Show complete implementation across all layers.
```

---

### Technique 3: Ask for Comparisons

```
Create a product creation function using three different approaches:

1. Simple approach (basic CRUD)
2. Intermediate approach (with services)
3. Advanced approach (with repositories, services, events)

For each:
- Show the code
- List pros/cons
- When to use it
- Performance implications
```

---

### Technique 4: Request Multiple Formats

```
Create a user authentication system.

Provide in these formats:
1. Step-by-step explanation (for learning)
2. Complete code (for implementation)
3. Architecture diagram (visual understanding)
4. Common mistakes (what NOT to do)
5. Testing examples (how to test it)
```

---

### Technique 5: Specify Constraints

```
Create a product API with these constraints:
- Must handle 10,000+ concurrent users
- Database queries must be optimized (no N+1)
- Response time < 200ms
- Cache frequently accessed data
- Use async jobs for heavy operations
- Must be testable

Show optimization techniques throughout.
```

---

## 5. What Makes Code Better?

### Criteria for Better Code

| Aspect | Good | Better | Best |
|--------|------|--------|------|
| **Readability** | Function names clear | Self-documenting with comments | Type hints + clear logic + docs |
| **Performance** | Works | Optimized queries | Cached, async jobs, indexed |
| **Maintainability** | Follows pattern | Follows SOLID principles | Enterprise-grade architecture |
| **Error Handling** | Basic try-catch | Custom exceptions | Comprehensive error strategy |
| **Testing** | Can be tested | Unit tests included | Unit + Feature + Integration tests |
| **Security** | No SQL injection | Input validation | Auth, authorization, rate limiting |
| **Scalability** | Single server | Optimized | Multi-server ready, async |

---

## 6. Prompting for Code Quality

### Prompt for SOLID Principles

```
Create a product service following SOLID principles:

S - Single Responsibility: Each class has one job
O - Open/Closed: Open for extension, closed for modification
L - Liskov Substitution: Subtypes replaceable with parent type
I - Interface Segregation: Small, specific interfaces
D - Dependency Inversion: Depend on abstractions

Show how each principle is applied in the code.
```

---

### Prompt for Performance

```
Create a product listing API that:
- Handles 1M+ products efficiently
- Returns results in < 100ms
- Uses pagination (show only what's needed)
- Implements caching strategy
- Optimizes database queries
- Uses proper indexing strategy

Explain each optimization technique used.
```

---

### Prompt for Security

```
Create a product API with security best practices:
- Input validation
- SQL injection prevention
- XSS protection
- CSRF protection
- Rate limiting
- Authentication & authorization
- Data encryption where needed

Show security implementation for each vulnerability.
```

---

### Prompt for Testing

```
Create a product service with comprehensive tests:
- Unit tests for business logic
- Feature tests for API endpoints
- Mock external dependencies
- Test error scenarios
- Test edge cases
- Include test data factories

Show test setup, fixtures, and assertions.
```

---

## 7. Step-by-Step Prompting Strategy

### Strategy: Build from Simple to Complex

**Step 1: Start Simple**
```
Create a basic Product model with name, price, quantity fields.
```

**Step 2: Add Validation**
```
Extend the Product creation with validation:
- Name required, max 255 chars
- Price required, must be > 0
- Quantity required, must be >= 0
```

**Step 3: Add Business Logic**
```
Add a service layer that:
- Validates inputs
- Generates unique SKU
- Sets default status to active
- Returns created product
```

**Step 4: Add Data Access**
```
Create a repository layer with:
- Create product
- Find product by ID
- Update product
- Delete product
```

**Step 5: Add API Layer**
```
Create controller endpoints:
- POST /api/products (create)
- GET /api/products/{id} (show)
- PUT /api/products/{id} (update)
- DELETE /api/products/{id} (delete)
```

**Step 6: Add Advanced Features**
```
Add these features:
- Caching for performance
- Events when product created/updated
- Async image processing jobs
- Rate limiting
- Full test coverage
```

---

## 8. Prompt Examples by Scenario

### Scenario 1: New Feature Implementation

```
Feature: Product Review System

Context:
- Users can review products
- Reviews have rating (1-5) and comment
- Products show average rating
- Only verified buyers can review

Provide:
1. Database migrations for reviews table
2. Product & Review models with relationships
3. Review validation rules
4. ReviewService for business logic
5. ReviewRepository for data access
6. API endpoints (create, update, delete review)
7. Calculate average rating when review added/deleted
8. Full test coverage
```

---

### Scenario 2: Performance Optimization

```
Problem:
My product listing API returns 10,000 products and takes 5 seconds.

Current approach:
```php
$products = Product::all();
```

Requirements:
- Response time < 500ms
- Show paginated results (20 per page)
- Sort by name/price
- Filter by category
- Cache results appropriately
- Optimize queries

Provide optimized implementation with:
- Pagination strategy
- Query optimization
- Caching layer
- Index recommendations
- Performance benchmarks
```

---

### Scenario 3: Bug Fix

```
Bug Report:
When creating multiple products quickly, SKU sometimes duplicates.

Current Code:
```php
public function generateSku() {
    return 'SKU-' . time();
}
```

Issues:
- Uses timestamp (not unique in same second)
- Concurrent requests cause duplicates

Requirements:
- Unique SKU even with concurrent requests
- Format: SKU-XXXXX (numbers only after SKU-)
- Fast generation

Provide:
- Root cause explanation
- Fixed implementation
- Testing scenarios to verify fix
- Alternative approaches
```

---

## 9. Red Flags - What NOT to Do

### ❌ Don't Ask Vague Questions
```
"write me code" → Too vague
```

### ❌ Don't Mix Multiple Requests
```
"create a product, user, and order system" → Too much at once
```

### ❌ Don't Forget Context
```
"how do I optimize this?" → Missing architecture details
```

### ❌ Don't Expect Perfect Code First Time
```
Ask for code → Review it → Ask for improvements → Refine
```

### ❌ Don't Ignore Best Practices
```
"just make it work quickly" → Technical debt accumulates
```

---

## 10. Follow-Up Questions to Ask

After getting initial code, ask:

```
1. "Why did you choose this approach?"
2. "What are the potential performance issues?"
3. "How would this scale with 1M records?"
4. "What edge cases should I handle?"
5. "How do I test this?"
6. "What security concerns should I address?"
7. "How would you improve this further?"
8. "What are the trade-offs?"
9. "Is there a simpler way to do this?"
10. "How does this compare to alternative approaches?"
```

---

## 11. Prompting for Explanations

### Prompt to Understand Code
```
Explain this code in simple terms:

[paste code]

Break down:
1. What does each part do?
2. Why is it written this way?
3. What would happen if we changed it?
4. What are the potential problems?
5. How would you improve it?

Use simple language and examples.
```

---

### Prompt for Learning
```
Teach me about [topic: N+1 queries] in Laravel.

Include:
1. What is the problem?
2. Why does it happen?
3. Real example showing the problem
4. Step-by-step solution
5. Best practices to avoid it
6. Performance comparison (before/after)
7. Testing to verify fix

Use beginner-friendly language.
```

---

## 12. Best Practices for Prompting

✅ **Be Specific** - Exact requirements, not vague ideas
✅ **Provide Context** - Project type, scale, constraints
✅ **Show Examples** - Share current code or desired output
✅ **State Constraints** - Performance, security, scalability needs
✅ **Request Format** - How you want code/explanation
✅ **Ask for Reasoning** - Why certain approaches were chosen
✅ **Request Tests** - Testing should be part of the output
✅ **Follow Up** - Ask clarifying questions
✅ **Iterate** - Refine prompts based on responses
✅ **Review Output** - Check code before using

---

## 13. Complete Example Prompt

```
I'm building a Laravel REST API for an e-commerce platform.

Feature: Product Management System

Requirements:
- CRUD operations for products
- Products have: name, description, price, quantity, category, SKU
- Validation: name (required, 3-255 chars), price (required, > 0), qty (>= 0)
- Auto-generate unique SKU in format: PROD-XXXXX
- Return 404 if product not found
- Return validation errors with field-specific messages
- Cache product list (invalidate on create/update/delete)
- Paginate results (20 per page)

Architecture Requirements:
- Use Repository pattern for data access
- Use Service layer for business logic
- Use Form Requests for validation
- Use Policies for authorization
- Follow Laravel best practices
- Include error handling

Deliverables:
1. Migration file
2. Product model
3. ProductRepository class
4. ProductService class
5. StoreProductRequest validation
6. ProductController with all CRUD methods
7. Routes (api.php)
8. Usage examples
9. Test examples (at least 3 key tests)

Include:
- Inline comments explaining logic
- Type hints on all methods
- Comprehensive error handling
- Clear success/error responses

Output Format:
- Code blocks with file paths
- Brief explanation of each component
- Performance considerations
```

---

## 14. Checklist for Better Code Prompts

- [ ] Clear context provided (what you're building)
- [ ] Specific request (not vague)
- [ ] Requirements listed (exact needs)
- [ ] Constraints mentioned (performance, security, scale)
- [ ] Architecture preference stated (patterns to follow)
- [ ] Output format requested (code, explanation, both)
- [ ] Examples provided (current code or desired output)
- [ ] Testing expectations (unit/feature/integration)
- [ ] Follow-up questions prepared (to refine understanding)
- [ ] Review plan in mind (how you'll evaluate output)

---

## 15. Summary: The Formula for Best Code

```
CLEAR PROMPT
    ↓
SPECIFIC REQUEST
    ↓
DETAILED REQUIREMENTS
    ↓
ARCHITECTURE CHOICE
    ↓
QUALITY STANDARDS
    ↓
FOLLOW-UP REFINEMENT
    ↓
BETTER CODE ✓
```

Remember: **The better your prompt, the better the code you receive.**
Invest time in writing clear, detailed prompts = Better, production-ready code.
