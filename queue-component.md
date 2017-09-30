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

### create_queue(name, description)

returns success

### delete_queue(name)

returns success

### getAllQueues()

returns list of queues