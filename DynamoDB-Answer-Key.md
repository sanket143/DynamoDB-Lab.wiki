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
Subscriptions.uid
Subscriptions.topic
```

- User voting :+1: or :-1: for an answer

```
Answer.upvote
Answer.downvotes
```

<div style="page-break-after: always;"></div>

### **Q1. Provide key-value DB desing**

```
Users {
  uid: HASH,
  password,
  email,
}

Questions {
  uid: HASH,
  question_text: SORT,
  timestamp,
}

Answers {
  question_text: HASH,
  upvotes: SORT,
  answer_text,
  uid,
  downvotes,

  uid-index: GlobalSecondaryIndex {
    uid: HASH,
  },
}

Subscriptions {
  topic: HASH,
  uid: SORT,
}
```

### **Provide code for performing each of the above database operations.**

1. **Registers on the site**

```python
table = dynamodb.Table("Users")
item = {
  "uid": 1,
  "password": password,
  "email": email,
  "subscribed_topic": []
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
  "uid": uid
}
table.put_item(Item=item)
```

4. **User subscribing to one or more topics**

```python
table = dynamodb.Table("Users")
table.update_item(
  Key={ "uid": uid },
  UpdateExpression="SET subscribed_topics = list_append(subscribed_topics, :new_topics)",
  ExpressionAttributeValues={
    ":new_topics": list_of_topics
  }
)
```

<div style="page-break-after: always;"></div>

5. **User voting :+1: or :-1: for an answer**

```python
table = dynamodb.Table("Users")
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
table.query(
  KeyConditionExpression=Key("uid").eq(uid)
)
```

7. **List all answers for a given "question\_text"**

```python
table = dynamodb.Table("Answers")
table.query(
  KeyConditionExpression=Key("question_text").eq(question_text),
  ScanIndexForwared=False
)
```

8. **List all answers for a given uid**

```python
table = dynamodb.Table("Answers")
table.query(
  IndexName="uid-index",
  KeyConditionExpression=Key("uid").eq(uid)
)
```

<div style="page-break-after: always;"></div>

9. **List all answers for a given uid having ThumpsUp >= 10**

```python
table = dynamodb.Table("Answers")
table.query(
  IndexName="uid-index",
  KeyConditionExpression=Key("uid").eq(uid),
  FilterExpression="upvotes >= 10"
)
```

10. **List users who are subscribed to a given topic**

```python
table = dynamodb.Table("Subscriptions")
table.query(
  KeyConditionExpression=Key("topic").eq(topic),
)
```
