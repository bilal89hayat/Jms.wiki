Two Types :

1. Point To Point        -- Queue is used.
2. Publisher/Subscriber  -- Topic is used and it can be Durable or Non-Durable.

==== **Point To Point** ==== 

1. Single sender and single receiver
2. Multiple sender and single receiver
3. Single sender and multiple receivers, **but message will be available to only one receiver**, depending on filtering.
   i.e messages can be receiver specific.
4. Multiple sender and multiple receiver, **but message will be available to only one receiver**, depending on filtering.
   i.e messages can be receiver specific.

_**The receiver always acknowledges the message received.**_ 


++++++++++++++++++++++++++++++++++++++++++++++++++

==== **Publisher/Subscriber** ====

1. Single Publisher and multiple Subscribers.
2. Multiple Publishers and multiple Subscribers.

Copy of a single message will be published to every subscriber, and Topic is being used here instead of queue. 

**No Acknowledgement.**


