# Asynchronous Graph Processing
## Giraph Unchained (Ravi)
* Push (Giraph) vs. Pull (GraphLab) model
 * Push model has global barrier sync cost in all supersteps. Stragglers. 40% time for sync.
 * Push model: consistency issues, distributed locking
* BAP Model
 * Can receive messages from others in the same superstep rather than wait for next sstep. 
 * Global and local supersteps. Worker checks if msg[] available for vertex. If so next local sstep, else global barrier.
  * Max Vetex: Works well
  * SSSP: Short attention span, responding to each message, generating a lot of messages.
  * PR: Correctness may be a problem
* **Features*
 * Leak messages from current sstep to workers
 * Decide to go to global barrier when stragglers processing local ssteps in few workers?