bfit has a large number of features. Here we cover the core functionality. 

# View a file in detail

On the inspect tab, type in the year and run number, then press "Fetch" to view the run header. Try with `2020` and `40123` for a SLR run, or `40037` for a resonance. You should see something like the below image. 

[[images/inspect_tab.png]]

Notes: 

* Clicking "Draw" also fetches the run.
* Use the periodic redraw option to update the drawn window and see data as it is saved by the DAQ.
* If the run number is not completed (ex: `401`), the run auto-completes to the latest run starting with those digits (so, `40199`).

# Fetch files in preparation for fitting

Head to the fetch tab. Again, type in the year and run number and click on "Fetch" to get the data. Try fetching runs `40123, 40127` from the year `2020` to get the below screen. 

[[images/fetch_tab.png]]

Notes: 

* You can fetch ranges of data and merge runs as well. See [here](https://github.com/dfujim/bfit/wiki/Fetching-Sequences-and-Merging-Runs) for more details. 
* The bins you omit will be omitted from the fit as well, but the rebin value will not unless specified in the fit tab. 
* Click on the green run info to de-select it without having to remove it.

# Fitting your data

After fetching the data, you will now see that the fit tab is populated with your runs. If you click "Fit", the program will run but the fit quality will be poor because the single exponential function happens to be a terrible choice for this data. Select the stretched exponential function ("Str Exp") and click fit again. You will see a popup with the fit lines superimposed on the data, and the below fit results. 

[[images/fit_tab.png]]

Notes:

* While the SLR fitting is quite robust, the resonances need well-set initial parameters to converge. Click on the "Initial Value" button to set these values graphically for each run.
* You can draw and fit the parameters of these initial fits using the interface on the right. 
* Select alternate minimizers from the menu bar at the top. Note that the minuit option will be very slow, especially in the case of shared parameters. This is the only option which will give you asymmetric errors though. 
* Global fitting can be slow. Try it in steps: fit with no shared parameters, set result as P0, then share the parameters and fit again. 
* After fitting you will be able to draw the fit lines and residuals from the fetch tab. 