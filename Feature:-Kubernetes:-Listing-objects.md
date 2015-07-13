List objects in Kubernetes cluster

### Notes

 * Objects: This is referring to the resources or items in kubernetes, such as pods, services, endpoints, replication controllers.

### Stories

**Phillip J. Fry** leads a small IT at a moderately sized firm. His company has a modest data center.

Phillip wants to run application 'Poppler.io'. In order to meet regulatory requirements he needs to run the application 'in house'. Phillip has deployed 'Poppler.io' to a a Kubernetes cluster running with spare capacity. Phillip wants to list the container Endpoints and look at the details of what the frontend service Endpoint is connected to.

**Hermes Conrad** is the VP of engineering at a large corporation. 

Hermes is exploring Kubernetes as a way to orchestrate containers. He has just setup a Kubernetes master, and wants to add further machines. Hermes has no deep knowledge of Kubernetes, but Docker was seemed easy to discover hands-on, and wants to do the same here. Hermes has deployed services to a Kubernetes cluster, and wants to look at all the objects it consists of.

### Workflows

Phillip:
 * Opens the Kubernetes dashboard in Cockpit
 * Moves to the Browse view
 * Clicks on the 'Endpoints' tab.
 * Scrolls down to the frontend Endpoint.

Hermes:
...

### Implementation Notes and Technical Limitations

...

### Wireframes

...

### Prior art

![](https://regmedia.co.uk/2015/04/06/tectonic.png)
![screenshot from 2015-07-13 14-17-04](https://cloud.githubusercontent.com/assets/795070/8649379/05fdaa0a-296a-11e5-889d-d881dcee9c22.png)
![screenshot from 2015-07-13 14-17-13](https://cloud.githubusercontent.com/assets/795070/8649381/06b12e9a-296a-11e5-89b3-782da3c04bef.png)
![screenshot from 2015-07-13 14-17-15](https://cloud.githubusercontent.com/assets/795070/8649380/06b02f90-296a-11e5-906f-165627f1ba75.png)

### Feedback

Please give feedback on the above! This is the place where those not working on the feature can provide insight, questions, limitations, notes etc.

 * ... (sign name) 
