# Insem 1: DynamoDB Answers

### **Listing Requirements**

- Registers on the site

```
User.uid
User.password
User.email
```

- Post a question

```
Question.question_text
Question.timestamp
Question.uid
```

- Post Answer

```
Answer.question_text
Answer.answer_seq_no
Answer.answer_text
Answer.timestamp
Answer.uid
```

- User subscribing to one or more topics

```
User.subscriptions
```

- User voting :+1: or :-1: for an answer

```
Answer.upvotes
Answer.downvotes
```

- List Users who are subscribed to a give topic

```
Subscriptions.uid
Subscriptions.topic
```

<div style="page-break-after: always;"></div>

### **Q1. Provide key-value DB design**

```
Users {
  uid: HASH,
  password,
  email,
}

Questions {
  uid: HASH,
  question_text: RANGE,

  timestamp,
}

Answers {
  question_text: HASH,
  answer_seq_no: RANGE,
  
  answer_text,
  timestamp,
  downvotes,
  upvotes,
  uid,

  upvotes-index: LocalSecondaryIndex {
    question_text: HASH,
    upvotes: RANGE,
  },

  uid-index: GlobalSecondaryIndex {
    uid: HASH,
  },
}

Subscriptions {
  topic: HASH,
  uid: RANGE,
}
```

### **Q2. Provide code for performing each of the above database operations.**

1. **Registers on the site**

```python
table = dynamodb.Table("Users")
item = {
  "uid": uid,
  "password": password,
  "email": email
}
table.put_item(Item=item)
```

<div style="page-break-after: always;"></div>

2. **Post a question**

```python
table = dynamodb.Table("Questions")
item = {
  "question_text": question_text,
  "timestamp": timestamp,
  "uid": uid
}
table.put_item(Item=item)
```

3. **Post Answer**

```python
table = dynamodb.Table("Answers")
item = {
  "question_text": question_text,
  "answer_seq_no": answer_seq_no,
  "answer_text": answer_text,
  "timestamp": timestamp,
  "uid": uid,
  "upvotes": 0,
  "downvotes": 0
}
table.put_item(Item=item)
```

4. **User subscribing to one or more topics**

```python
table = dynamodb.Table("Subscriptions")
item = {
  "uid": uid,
  "topic": topic
}
table.put_item(Item=item)
```

<div style="page-break-after: always;"></div>

5. **User voting :+1: or :-1: for an answer**

```python
table = dynamodb.Table("Answers")
table.update_item(
  Key={
    "question_text": question_text,
    "answer_seq_no": answer_seq_no
  },
  UpdateExpression="ADD upvotes :upvoted, downvotes :downvoted",
  ExpressionAttributeValues={
    ":upvoted": upvoted,
    ":downvoted": downvoted
  }
)
```

6. **List all questions posted by a User**

```python
table = dynamodb.Table("Questions")
resp = table.query(
  KeyConditionExpression="uid = :uid",
  ExpressionAttributeValues={
    ":uid": uid
  }
)
```

7. **List all answers for a given "question_text"**

```python
table = dynamodb.Table("Answers")
table.query(
  IndexName="upvotes-index",
  KeyConditionExpression="question_text = :question_text",
  ScanIndexForward=False,
  ExpressionAttributeValues={
    ":question_text": question_text
  }
)
```

<div style="page-break-after: always;"></div>

8. **List all answers for a given uid**

```python
table = dynamodb.Table("Answers")
table.query(
  IndexName="uid-index",
  KeyConditionExpression="uid = :uid",
  ExpressionAttributeValues={
    ":uid": "four"
  }
)
```

9. **List all answers for a given uid having ThumpsUp >= 10**

```python
table = dynamodb.Table("Answers")
table.query(
  IndexName="uid-index",
  KeyConditionExpression="uid = :uid",
  FilterExpression="upvotes >= :limit",
  ExpressionAttributeValues={
    ":uid": "four",
    ":limit": 10
  }
)
```

10. **List users who are subscribed to a given topic**

```python
table = dynamodb.Table("Subscriptions")
table.query(
  KeyConditionExpression="topic = :topic",
  ExpressionAttributeValues={
    ":topic": "typescript"
  }
)
```
