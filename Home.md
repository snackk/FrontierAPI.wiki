**FrontierAPI** is an approach to solve transactions spread across different microservices.
FrontierAPI is **not JTA compliant**, and it is not intended to be a XA like transaction, in which the resource get's locked by larges amount of time, resulting in strong coupling between services and limits the concurrency for the microservices. 

It is intended, though, to follow microservices pattern, to maintain its loose coupling while maintaining a consistent state of representation across the different microservices. 

In FrontierAPI, microservices that are apart of a larger transaction are consider participants. When a given participant starts a stream of transactions it will register on the API how to compensate his part of the transaction, the API will later manage if the transaction is successful, if all participants report successfully, or failed, in which case it will trigger the compensation to happen in each participant.

As an example, when a Pet Owner schedules a visit to the Vet, the Visit Service may take an optimistic approach and schedules the visit for a particular hour, even though the Vet may already have that hour filled. For this specific case the participant would register a compensation transaction in the API to undo the schedule of the appointment. 

![Sequence Diagram](https://drive.google.com/uc?id=1yqqcCA3wyYjEba1n1Lz40vysvN9MfoGJ)