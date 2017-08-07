Welcome to the Harbour wiki!

## FAQ

#### Q: Does there exist any documentation(s) about Harbour?
   * Answers:
     - [Yes! Please see **<u>Harbour Reference Guide</u>**](https://harbour.github.io/doc/)
     - See also these links:
       * [Harbour for beginners (by Alexander Kresin)](http://www.kresin.ru/en/hrbfaq_3.html)
       * [Juan Luis Gamero's sandbox](https://github.com/zgamero/sandbox/wiki)
       * [Harbour Functions Dictionary](https://github.com/Petewg/harbour-core/wiki)
         
      - (more to come soon..)

---
#### Q: Is it safe to use <s>unstable</s> [nightly version?](https://sourceforge.net/projects/harbour-project/files/binaries-windows/nightly/)
   * [Answer 1](https://groups.google.com/d/msg/harbour-users/2fwUzdKwpKA/32nI4WhZLfYJ)   
   * [Answer 2](https://groups.google.com/d/msg/harbour-users/Ro99f8S6my0/KvfjhCx_jE4J)

---
#### Q: Would an application compiled as 64 bit by Harbour operate faster on a 64 bit machine vs the same application compiled as 32 bit on the same 64 bit machine? 
  * Answer (by Przemek):   
     **Yes it will.** Mostly due to the cost of switching between kernel and
user space. In 64 bit mode we have extremely huge address space so
it's possible to set fixed addresses for user space and kernel space
and never reload memory descriptors when execution context is changed.
Here depending on the OS and type of application )how many times
system functions are called) the speed difference can be quite huge.
Additional speed up is also reached due to wider set of machine
instructions and completely new C ABI which uses extended 64-bit
registers to pass parameters when C functions are called. This
gives about **10-15% speed improvement** in case of Harbour HVM.



