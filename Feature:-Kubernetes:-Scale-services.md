Scale services running on a Kubernetes cluster.

### Notes

 * In Kubernetes 'Replication Controllers' actually scale pods. In the mind of the user, they are scaling the service. This feature is written from the user's point of view.

### Stories

**Phillip J. Fry** leads a small IT at a moderately sized firm. His company has a modest data center.

Phillip wants to run application 'Poppler.io'. In order to meet regulatory requirements he needs to run the application 'in house'. Phillip has deployed 'Poppler.io' to a a Kubernetes cluster running with spare capacity. The frontend of the application has been laggy. Instead of just one frontend, he wants three to process requests.

**Hermes Conrad** is the VP of engineering at a large corporation. 

Hermes is exploring Kubernetes as a way to orchestrate containers. He has just setup a Kubernetes master, and wants to add further machines. Hermes has no deep knowledge of Kubernetes, but Docker was seemed easy to discover hands-on, and wants to do the same here. Hermes has deployed services to a Kubernetes cluster, and now wants to try scaling one of them up to 50 instances.

### Workflows

Phillip:
 * Opens the Kubernetes dashboard in Cockpit
 * Sees list of Kubernetes services running on cluster
 * Clicks the 'Adjust' icon button on the service
 * A dialog pops up.
 * In the dialog Phillip sees the various replication controller names associated with that service, and a replicas number, than can be adjusted.
 * Philip types '3' in the field, and completes the dialog.
 * Back in the services view, he sees the containers column reflecting the the new number of replicas and that containers are starting.

Hermes:
 * Work flow as above.

### Implementation Notes and Technical Limitations

...

### Wireframes

...

 * https://github.com/cockpit-project/cockpit-design/tree/master/kubernetes

### Prior art

...

### Feedback

Please give feedback on the above! This is the place where those not working on the feature can provide insight, questions, limitations, notes etc.

 * ... (sign name) 
