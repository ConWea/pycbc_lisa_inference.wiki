# Overview

This section displays and outlines the current progress with each signal found within the LDC Sangria MBHB open data set. Currently, we have split this into two sections depending on the model used for the inference, the two being marginalized phase and relative binning. We use either green, yellow or red highlighter on the signal to indicate the progress being made in determining the signal parameters. 

General comment: Need to enforce m1 > m2 in the plots! 

## Marginalized phase

<details>
  <summary> 0 🟨 </summary> 
  
  Reading in more data has helped, the inferred values are closer to the true value but still off slightly. Can run with more data (that keeps within binary range) unless reduce the amount read in after merger? Going to keep the length of data the same for now and allow more parameters to vary.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/0/)

  ![marge0](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/0/marge0.png)

</details>


<details>
  <summary> 1 🟥 </summary>
  
  Most recent run did not complete! Not finding the signal at all. Maybe simplify the configs first.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/1/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/1/params.txt)

  ![marge1](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/1/margephase_plot1.png)

</details>

<details>
  <summary> 2 🟩 </summary>
  
  Found masses, spins and distance in 90% confidence interval. Next to do - Perform full run (sky params).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/2/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/2/params.txt)

  ![marge2](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/2/margephase_plot2.png)

</details>


<details>
  <summary> 3 🟩  </summary>
  
  Found masses and spins in 90% confidence interval. The distance however is slightly off. Next to do - Perform full run (sky params).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/3/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/3/params.txt)

  ![marge3](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/3/margephase_plot3.png)

</details>


<details>
  <summary> 4 🟩  </summary>
  
  Found masses and spins in 90% confidence interval. The distance however is slightly off. Next to do - Perform full run (sky params).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/4/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/4/params.txt)

  ![marge4](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/4/margephase_plot4.png)

</details>


<details>
  <summary> 5 🟥  </summary>
  
  Most recent run did not complete! Something quite off here. Investigate config files to ensure the run completes first!

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/5/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/5/params.txt)

  ![marge5](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/5/margephase_plot5.png)

</details>


<details>
  <summary> 6 🟥  </summary>
  
  Similar to above, something is broken here. Try restricting the config files to find the signal!

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/6/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/6/params.txt)

  ![marge6](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/6/margephase_plot6.png)

</details>


<details>
  <summary> 7 🟨 </summary>
  
  Better than last run, by increasing the data given to the run seems to have caught something, but still needs tweaking.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/7/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/7/params.txt)

  ![marge7](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/7/marge7_new.png)

</details>


<details>
  <summary> 8 🟩 </summary>
  
  Some reflection in the plot as m1 > m2 not enforced. Enforce this first before running again? SNR seems quite small...

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/8/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/8/params.txt)

  ![marge8](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/8/margephase_plot8.png)

</details>


<details>
  <summary> 9 🟩  </summary>
  
  Expanded data being read in but this run did not complete! Last run worked well, but clear relfections due to m1 > m2 not being enforced. Run again with previous length of data (start -655360, end 655360) and enforce mass constraints.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/9/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/9/params.txt)

  ![marge9](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/9/margephase_plot9.png)

</details>


<details>
  <summary> 10 🟨 </summary>
  
  Most recent run did not complete! Reading in more data has lead to a worse inference plot. Rerun again with similar data as signal 9. 

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/10/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/10/params.txt)

  ![marge10](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/10/margephase_plot10.png)

</details>


<details>
  <summary> 11 🟨 </summary>
  
  Previous run was better than most recent. Again, reading in more data has lead to worse results. Previous run with -655360, 655360 gave a green result. Now the signal has been missed altogether! Run again with less data to ensure less data being read in has lead to this. 

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/11/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/11/params.txt)

  ![marge11](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/11/margephase_plot11.png)

</details>


<details>
  <summary> 12 🟩 </summary>
  
  Latest run (reading in more data) has found both masses and spins within 90% confidence. Maybe run again with even more data to check for further improvement. 

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/12/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/12/params.txt)

  ![marge12](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/12/marge12_new.png)

</details>


<details>
  <summary> 13 🟥  </summary>
  
  Still not finding this signal. Investigate.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/13/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/13/params.txt)

  ![marge13](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/13/margephase_plot13.png)

</details>


<details>
  <summary> 14 🟨 </summary>
  
  Again, reading in more data has lead to a worse result here. Try to reproduce previous inference with less data.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/14/)

  [link to "true" values](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/14/params.txt)

  ![marge14](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/14/margephase_plot14.png)

</details>




## Relative binning

<details>
  <summary> 0 🟨 </summary>
  
  ![relbin0](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot0.png)

</details>


<details>
  <summary> 1 🟨 </summary>
  
  ![relbin1](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot1.png)

</details>

<details>
  <summary> 2 🟨 </summary>
  
  ![relbin2](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot2.png)

</details>

<details>
  <summary> 3 🟨 </summary>
  
  ![relbin3](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot3.png)

</details>

<details>
  <summary> 4 🟨 </summary>
  
  ![relbin4](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot4.png)

</details>

<details>
  <summary> 5 🟨 </summary>
  
  ![relbin5](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot5.png)

</details>

<details>
  <summary> 6 🟨 </summary>
  
  ![relbin6](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot6.png)

</details>

<details>
  <summary> 7 🟨 </summary>
  
  ![relbin7](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot7.png)

</details>

<details>
  <summary> 8 🟨 </summary>
  
  ![relbin8](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot8.png)

</details>

<details>
  <summary> 9 🟨 </summary>
  
  ![relbin9](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot9.png)

</details>

<details>
  <summary> 10 🟨 </summary>
  
  ![relbin10](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot10.png)

</details>

<details>
  <summary> 11 🟨 </summary>
  
  ![relbin11](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot11.png)

</details>

<details>
  <summary> 12 🟨 </summary>
  
  ![relbin12](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot12.png)

</details>

<details>
  <summary> 13 🟨 </summary>
  
  ![relbin13](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot13.png)

</details>

<details>
  <summary> 14 🟨 </summary>
  
  ![relbin14](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/relbin/relbin_plot14.png)

</details>






