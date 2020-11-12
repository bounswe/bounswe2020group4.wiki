### Time & Location
* November 12th 2020, 20:00
* Zoom

### Attendees
- [x] Koray Çetin
- [x] Mehmet Erdinç Oğuz
- [x] M. Olcayto Türker
- [x] Veli Can Ünal

### Agenda
* How to share the diagram edit workload?
* Work on the diagrams during the meeting.
* How to update the diagrams, if not finished?
* Which tool are we going to use for auto-deployment?
* When to start coding?

### Decisions
* We made the following updates to the class diagram.
    * Added product campaign related classes(and their attributes)
    * Added new attributes for classes such as product, vendor, registereduser etc.
    * Deleted some of the classes which are irrevelant to the project's final form.

* We decided to add 4 more sequence diagrams, which can help the customer to understand the functionalities that we are going to show during the demo. The diagrams will be shared among each other. Each backend member will add one new sequence diagram:
    * **Mehmet Erdinç Oğuz:** Show product.
    * **Olcayto Türker:** Login/signup.
    * **Veli Can Ünal:** Search product.
    * **Koray Çetin:** Show category content.

* We will work over the class diagram during our next meeting, which is planned to be on next Monday.

* We decided to have a deployed backend until the next meeting. We shared the required tasks among each other as below:
    * AWS setup 
    * Docker (or/with Kubernetes) setup
    * Jenkins or Kubernetes setup
        * **ASSIGNEE:** Mehmet Erdinç Oğuz
        * **ASSIGNEE:** Veli Can Ünal
        * ***NOTE:*** *We will decide whether to use Kubernetes until Sunday.*
    * Database setup
    * Add some models to db
    * Create some endpoints as a start
    * Connect the endpoints with the database
        * **ASSIGNEE:** Koray Çetin
        * **ASSIGNEE:** Olcayto Türker

***Deadline:*** *16.11.2020*

