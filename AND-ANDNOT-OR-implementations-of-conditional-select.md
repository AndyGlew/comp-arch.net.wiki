Whenever you are talking about conditional select operations like CSEL or CMOV
you have to compare them to the null hypothesis

~~~
  Branchless conditional select
     regMask := all zeros are all ones according to condition
     rtmp1 := AND regMask,regS1
     rtmp0 := ANDNOT regMask,regS0
     rDest := OR rtmp0, rtmp1
~~~

Similarly for vectors.


I suppose this is only the null hypothesis from branchless code.

Branch control flow is often even more attractive.

