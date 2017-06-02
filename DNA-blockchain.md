The DNA blockchain is the mechanism implemented to ensure the replication of the changes over the DNA, each block in the blockchain carries one DNA operation. Different operations are supported by different payloads in the protocol set of the tissue. 

Normally the DNA implements twice the same method (for example addCell()), one implementation is the externall call from the cell to the DNA to request the execution of the required operation, the second implementation is the DNA internal implementation that does not start another replication over the blockchain.

When a cell joins the tissue it receives the DNA and the blockchain, this ensures that the cell has the last state of the tissue DNA and also all the operations from the beginning of the tissue until that moment in time.

For more information about blockchain please visit the [Wikipedia page](https://en.wikipedia.org/wiki/Blockchain).