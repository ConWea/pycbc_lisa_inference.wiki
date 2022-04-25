# Overview

This section displays and outlines the current progress with each signal found within the LDC Sangria MBHB open data set. Currently, we have split this into two sections depending on the model used for the inference, the two being marginalized phase and relative binning. We use either green, yellow or red highlighter on the signal to indicate the progress being made in determining the signal parameters. 

All current config files, TDI frame files and psd's can be found on HAWK at: 

`/nfshome/store03/users/connor.weaving/ian_bbhx/inference/Sangria_v2 `

General comment: Need to enforce m1 > m2 in the plots! 

## Marginalized phase

<details>
  <summary> 0 🟨 running...</summary> 
  
  Reading in more data has helped, the inferred values are closer to the true value but still off slightly. Can run with more data (that keeps within binary range) unless reduce the amount read in after merger? Going to keep the length of data the same for now and allow more parameters to vary.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/0/)

  ![marge0](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/0/marge0.png)

</details>


<details>
  <summary> 1 🟥 running...</summary>
  
  Most recent run did not complete! Not finding the signal at all. Maybe simplify the configs first. Ran with new configs which reduce the range of distance. 

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/1/)

  ![marge1](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/1/margephase_plot1.png)

</details>

<details>
  <summary> 2 🟩 running...</summary>
  
  Found masses, spins and distance in 90% confidence interval. Next to do - Perform full run (sky params).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/2/)

  ![marge2](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/2/old/margephase_plot2.png)

</details>


<details>
  <summary> 3 🟩  running...</summary>
  
  Found masses and spins in 90% confidence interval. The distance however is slightly off. Next to do - Perform full run (sky params).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/3/)

  ![marge3](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/3/marge3_new.png)

</details>


<details>
  <summary> 4 🟩 running...</summary>
  
  Found masses and spins in 90% confidence interval. The distance however is slightly off. Next to do - Perform full run (sky params).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/4/)

  ![marge4](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/4/margephase_plot4.png)

</details>


<details>
  <summary> 5 🟨 running...</summary>
  
  Most recent run did not complete! Something quite off here. I have included sky parameters in the search here as this signal is very high SNR. 

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/5/)

  ![marge5](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/5/margephase_plot5.png)

</details>


<details>
  <summary> 6 🟥  running...</summary>
  
  It seems like the last run actually asked for data that started before the actual data started! Previous was (-9830400,655360), but tc was 8746488. So changed range to (-4587520,655360). Not changed any other parameters.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/6/)

  ![marge6](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/6/margephase_plot6.png)

</details>


<details>
  <summary> 7 🟨 running...</summary>
  
  Better than last run, by increasing the data given to the run seems to have caught something, but still needs tweaking. Going to decrease the range of distance to search over!

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/7/)

  ![marge7](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/7/marge7_new.png)

</details>


<details>
  <summary> 8 🟩 running...</summary>
  
  A lot of reflection due to m1 ~ m2. Enfore this in plots for next result! Now running with sky params. Also room to read in more data so changing range from (-9830400,655360) to (-20316160,655360)

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/8/)

  ![marge8](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/8/margephase_plot8.png)

</details>


<details>
  <summary> 9 🟩  running...</summary>
  
  Rerunning with less data to confirm previous inference

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/9/)

  ![marge9](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/9/margephase_plot9.png)

</details>


<details>
  <summary> 10 🟨 running...</summary>
  
  Reran with less data to try and reproduce original good plot.

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/10/)

  ![marge10](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/10/margephase_plot10.png)

</details>


<details>
  <summary> 11 🟨 running...</summary>
  
  Rerunning with less data to reproduce previous "good" result (-655360,655360)

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/11/)

  ![marge11](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/11/margephase_plot11.png)

</details>


<details>
  <summary> 12 🟩 running...</summary>
  
  Last run improved by reading more data. Will increase data to (-20316160,655360), wont add any more parameters to search over just yet (unlike signal 8).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/12/)

  ![marge12](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/12/marge12_new.png)

</details>


<details>
  <summary> 13 🟥  running...</summary>
  
  (-9830400,655360) was too large and read in data beyond start! tc is 4800021. Rerun with (-655360,655360).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/13/)

  ![marge13](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/13/margephase_plot13.png)

</details>


<details>
  <summary> 14 🟨 running...</summary>
  
  Again, reading in more data has lead to a worse result here. Try to reproduce previous inference with less data (-655360,655360).

  [link to configs](https://ligo.gravity.cf.ac.uk/~connor.weaving/lisa_inference/coord_test/marge/14/)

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






