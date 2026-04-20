PUT vs PATCH (Detailed Explanation)
✅ 1. PUT (Full Update)
👉 What it does:
Replaces the entire resource
You must send complete data, even if only one field changes
📌 Example

Existing user:

{
  "name": "Vaishnavi",
  "age": 24,
  "city": "Hyderabad"
}
PUT request:
PUT /users/1
{
  "name": "Vaishnavi",
  "age": 25
}
⚠️ Result:
{
  "name": "Vaishnavi",
  "age": 25
}

👉 city is removed because PUT replaces everything

✅ Key Points:
Full replacement
Missing fields → removed
Idempotent (same request → same result)
Used when:
Updating entire form
Replacing object completely
✅ 2. PATCH (Partial Update)
👉 What it does:
Updates only specific fields
Sends only changed data
📌 Example

Existing user:

{
  "name": "Vaishnavi",
  "age": 24,
  "city": "Hyderabad"
}
PATCH request:
PATCH /users/1
{
  "age": 25
}
✅ Result:
{
  "name": "Vaishnavi",
  "age": 25,
  "city": "Hyderabad"
}

👉 Only age updated, rest unchanged

✅ Key Points:
Partial update
Efficient (less data sent)
Usually idempotent
Used when:
Editing one field (profile update)
Toggle status (active/inactive)
🔥 PUT vs PATCH (Interview Table)
Feature	PUT	PATCH
Update type	Full replace	Partial update
Data required	Complete object	Only changed fields
Risk	Data loss if fields missing	Safe (only updates needed)
Performance	Less efficient	More efficient
Idempotent	✅ Yes	✅ Usually
🔥 Real-World Example (Frontend Perspective)
✔ PUT use case:
Updating entire profile form
this.http.put('/api/user/1', fullFormData)
✔ PATCH use case:
Updating only profile picture
this.http.patch('/api/user/1', { profilePic: newUrl })

“PUT is used for full resource replacement, so we must send the complete object, and missing fields may get removed. PATCH is used for partial updates where only modified fields are sent, making it more efficient and safer for small changes.”
