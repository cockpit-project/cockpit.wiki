Managing Docker storage is an important feature for Atomic.

### Notes:

 * We want sane best practice and tools
   * https://trello.com/c/sBJogVoU/27-new-partitioning-defaults-for-atomic
   * http://www.projectatomic.io/docs/docker-storage-recommendation/
    * "it is not recommended to use Atomic Host before attaching an external volume"
 * Do you need to restart all over if you setup storage wrong?
 * Atomic needs better partitioning defaults
 * Perhaps by default use a VG which we can add volumes too?
   * Can we remove volumes from a VG?
 * How do we manage Docker data volumes?

### Stories:

Need to build the user stories and workflows that will drive design.