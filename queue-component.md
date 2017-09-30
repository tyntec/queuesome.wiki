### enqueue(qid, who)

returns `ticket number, current ticket, estimate`

### dequeue(qid, ticket number)

return new current ticket number and success or invalid qid, or ticket not found

### cancel(qid, ticket number)

return success or invalid qid or ticket not found

### query(who)

returns list of `qid, ticket number`

### status(qid)

returns current ticket number, size, average time per ticket

### createQueue(name, description)

returns success

### deleteQueue(name)

returns success

### getAllQueues()

returns list of QueueEntities

### getQueue(qid)

returns QueueEntity