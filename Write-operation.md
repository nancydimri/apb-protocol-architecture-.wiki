* Initial all the signals Psel=0 and Penable=0 ans Pwrite=0, it means by default it is in an idle state.  
* At the first clock, when Psel=1, Pwrite=1 and Penable=0, it is called set up state and this state address and data is available which is needed to transfer.  
* At second clock, Psel=1, Pwrite=1,Penable=1, it is called access state. If the Pready=1 the data is transferred to the same clock cycle.
*  If the data is not available then it comes back to an idle state. But if data is available then it comes back to the setup state.    