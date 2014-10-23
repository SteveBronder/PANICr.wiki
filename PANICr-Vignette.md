` 

<html xmlns="http://www.w3.org/1999/xhtml">

<head>

<meta charset="utf-8">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<meta name="generator" content="pandoc" />

<meta name="author" content="Steve Bronder" />

<meta name="date" content="2014-10-21" />



<style type="text/css">code{white-space: pre;}</style>
<style type="text/css">
table.sourceCode, tr.sourceCode, td.lineNumbers, td.sourceCode {
  margin: 0; padding: 0; vertical-align: baseline; border: none; }
table.sourceCode { width: 100%; line-height: 100%; }
td.lineNumbers { text-align: right; padding-right: 4px; padding-left: 4px; color: #aaaaaa; border-right: 1px solid #aaaaaa; }
td.sourceCode { padding-left: 5px; }
code > span.kw { color: #007020; font-weight: bold; }
code > span.dt { color: #902000; }
code > span.dv { color: #40a070; }
code > span.bn { color: #40a070; }
code > span.fl { color: #40a070; }
code > span.ch { color: #4070a0; }
code > span.st { color: #4070a0; }
code > span.co { color: #60a0b0; font-style: italic; }
code > span.ot { color: #007020; }
code > span.al { color: #ff0000; font-weight: bold; }
code > span.fu { color: #06287e; }
code > span.er { color: #ff0000; font-weight: bold; }
</style>
<style type="text/css">
  pre:not([class]) {
    background-color: white;
  }
</style>


</head>

<body>



<div id="header">
<h1 class="title">Panel Analysis of Nonstationarity in Idiosyncratic and Common Components</h1>
<h4 class="author"><em>Steve Bronder</em></h4>
<h4 class="date"><em>2014-10-21</em></h4>
</div>


<p>The purpose of this package is to perform the Panel Analysis of Nonstationarity in Idiosyncratic and Common Components from Bai and Ng (2004,2010). When working with large dimensional panels, standard pooled and aggregated nonstationarity tests tend to over-reject null hypothesis due to:</p>
<ol style="list-style-type: decimal">
<li>Curse of dimensionality</li>
<li>Cross-Correlation in panel structure</li>
<li>Weak strength to Large N or large T</li>
</ol>
<p>Instead of testing the data directly, PANIC performs a factor model to derive the common and idiosyncratic components of the panel. By using the BIC3 from Bai and Ng (2004) it is possible to determine the number of common components in panels that reduce cross correlation in the error term. In this vignette we will perform PANIC on three aggregate levels of National Income and Product Accounts in order to test these aggregates for aggregation bias</p>
<div id="vignette-info" class="section level2">
<h2>Vignette Info</h2>
<p>This vignette will use the functions <code>panic10()</code> and <code>panic04()</code> availabe through PANICr package. This package can be downloaded from github by using the <code>install_github()</code> function available in the package devtools.</p>
<pre class="sourceCode r"><code class="sourceCode r">
<span class="kw">install.packages</span>(<span class="st">&quot;devtools&quot;</span>)
<span class="kw">library</span>(devtools)
<span class="kw">install_github</span>(<span class="st">&quot;stevo15025/PANICr&quot;</span>)</code></pre>
<p>These functions perform a factor model on each level of aggregation, derive the common and idiosyncratic components, and then perform several pooled test statistics. One of several benefits of PANIC is that by reducing cross-correlation we allow valid pooling of individual statistics and so panel tests can be run that have reasonable strength.</p>
<p>Performing the factor analysis using BIC3, the criteria for determining the number of factors in our approximate factor model, allows us to determine whether the nonstationarity is pervasive, variable specific, or both.</p>
</div>
<div id="data" class="section level2">
<br>
<h2>Data</h2>
<p>The data we use is gathered from the <a href="http://www.bea.gov/iTable/iTableHtml.cfm?reqid=12&amp;step=3&amp;isuri=1&amp;1203=16">Price Indexes for Personal Consumption Expenditures by Type of Product</a> available from the BEA. The data is monthly from 1959 to 2013<a href="#fn1" class="footnoteRef" id="fnref1"><sup>1</sup></a>. At this point we run the data through <a href="https://www.census.gov/srd/www/winx13/">X-13</a><a href="#fn2" class="footnoteRef" id="fnref2"><sup>2</sup></a>.</p>
<p>After extracting each sector we divide them up into three seperate levels of aggregation from highest level of aggregation to lowest. To turn this dataset into year on year inflation we perform <span class="math">\(log(p_{t}/p_{t-12})\)</span>. The data is available already cleaned and manipulated as NIPAagg1, NIPAagg2, and NIPAagg3, respectively. The dimensions of the aggregates are (N=12,T=639), (N=46,T=639), (N=160,T=639), respectively.</p>
</div>
<div id="model" class="section level2">
<br>
<h2>Model</h2>
<p>Consider a factor analytic model:</p>
<p><span class="math">\(X_{it} = D_{it} + \lambda_{i}' F_{t} + e_{it}\)</span></p>
<p>Where <span class="math">\(D_{it}\)</span> is a polynomial trend function, <span class="math">\(F_{t}\)</span> is an <span class="math">\(r\times{1}\)</span> vector of common factors, and <span class="math">\(\lambda'_{i}\)</span> is a vector of factor loadings. The panel <span class="math">\(X_{it}\)</span> is the sum of a deterministic component <span class="math">\(D_{it}\)</span> , a common component <span class="math">\(\lambda_{i}' F_{t}\)</span>, and an error <span class="math">\(e_{it}\)</span> that is largely idiosyncratic. A factor model with <span class="math">\(N\)</span> variables has <span class="math">\(N\)</span> idiosyncratic components, but a smaller number of common factors.</p>
<p><span class="math">\(D_{it}\)</span> can be modeled by <span class="math">\(P\)</span>. In PANIC 2004, When the number of common factors is greater than one, <span class="math">\(P=1\)</span> and the deterministic trend has an individual specific fixed effect and time trend. When the number of common factors is equal to one, <span class="math">\(P=0\)</span> is an individual specific fixed effect. When the number of common factors is zero, <span class="math">\(P=0\)</span> is neither.</p>
<p>PANIC 2010 examines the data with ADF models A, B, and C. A assumes no deterministic component, B assumes a constant to allow for a fixed effect, and C allows a constant and a trend. Note that this is different than P as P is a data generating process while Models A, B, and C impose these constraints inside of the ADF test.</p>
<p>The benefit of this factor model is that, if the number of factors has been correctly determined, the error term will be largely idosyncratic and the common components will explain the largest variance of the data. To determine the approximate number of factors we use the BIC3 from Bai and Ng (2002) such that:</p>
<p><span class="math">\(BIC3 = V(k,\hat{F}^k)+k\hat{\sigma}^2 + \frac{(N+T-k)ln(NT)}{NT}\)</span></p>
<p><span class="math">\((k,\hat{F}^k)\)</span> is the average residual variance when k factors are assumed for each cross-section unit. <span class="math">\(\hat{\sigma}^2\)</span> is the mean of the error term squared over N and T.</p>
<p>Once we have this model we perform ADF style pooled tests on the idiosyncratic and common components. <code>panic04</code> and <code>panic10</code> ask for <em>nfac</em>, the number of estimated factors, <em>k1</em>, the maximum lag allowed in the ADF test, and <em>jj</em>, the criteria to determine the number of factors in our approximate factor model. To determine the lag of the ADF test Bai and Ng (2002) suggest <span class="math">\(4(\sqrt{\frac{T}{100}})\)</span>.</p>
<p>I utilize Bai and Ng’s (2002) third information criterion to determine the number of common factors. <em>nfac</em> is weak to underestimation so it is suggested to overestimate the number of factors. <em>jj</em> is an Integer 1 through 8. Choices 1 through 7 are respectively, IC(1), IC(2), IC(3), AIC(1), BIC(1), AIC(3), and BIC(3), respectively. Choosing 8 makes the number of factors equal to the number of columns whose sum of eigenvalues is less than or equal to .5. <code>panic10()</code> also has the option to run models on demeaned or non-demeaned data (TRUE or FALSE) which will return models A and B in the first case and C in the second.</p>
<div id="PANIC 2004" class="section level2">
<h2>PANIC 2004</h2>
<p>With this information it is now appropriate to start running our tests.</p>
<pre class="sourceCode r"><code class="sourceCode r">  <span class="kw">library</span>(PANICr)
  <span class="kw">data</span>(NIPAagg1)
  <span class="kw">data</span>(NIPAagg2)
  <span class="kw">data</span>(NIPAagg3)

agg1<span class="fl">.04</span> &lt;-<span class="st"> </span><span class="kw">panic04</span>(NIPAagg1,<span class="dv">9</span>,<span class="dv">7</span>,<span class="dv">8</span>)</code></pre>
<div id="aggregate-one-results-from-panic-2004" class="section level3">
<h3>Aggregate One Results from PANIC 2004</h3>
<table>
<thead>
<tr class="header">
<th align="left">Test</th>
<th align="left">Values</th>
<th align="left"></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Pooled Demeaned</td>
<td align="left">151.287625586434</td>
<td align="left">18.3723862242089</td>
</tr>
<tr class="even">
<td align="left">Pooled Idiosyncratic</td>
<td align="left">131.157425663919</td>
<td align="left">15.4668421381828</td>
</tr>
<tr class="odd">
<td align="left">Pooled Cointegration test</td>
<td align="left">197.117010015667</td>
<td align="left">24.9872880834621</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">Common Test</th>
</tr>
</thead>
<br>
<tbody>
<tr class="odd">
<td align="right">-5.719</td>
</tr>
<tr class="even">
<td align="right">-4.345</td>
</tr>
</tbody>
</table>
<p>Above is what all of the results will look like for <code>panic04()</code>. These tests are based on ADF tests and so our null hypothesis is non-stationarity and our alternative is stationarity. Pooled Demeaned is our pooled test statistic on the demeaned dataset. With a critical value of 2.87 we reject this test statistic and conclude stationarity.</p>
<p>Our pooled idiosyncratic test is the pooled test on the idiosyncratic component from our factor analysis. This test has a critical value of 1.64 (Bai and Ng(2004)) at the .05 percent level and so we reject our null and conclude stationarity. For the Pooled Cointegration test we assume a null that the estimated number of common factors is correct and an alternative of the number of common factors chosen is not equal to the true number of common factors.</p>
<p>If we have properly estimated the number of common factors then there should be no cointegration inside of our common components. Cointegration is a problem because it puts our ADF tests on the common components into question. For this test statistic we refer back to the table on page 1135 of Bai and Ng (2004). For convenince, I have posted these critical values below.</p>
</div>
</div>
<div id="critical-values-for-cointegration-test" class="section level2">
<h2>Critical Values for Cointegration test</h2>
<table>
<thead>
<tr class="header">
<th align="left">m</th>
<th align="left">.01</th>
<th align="left">.05</th>
<th align="left">.10</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">1</td>
<td align="left">-20.151</td>
<td align="left">-13.730</td>
<td align="left">-11.022</td>
</tr>
<tr class="even">
<td align="left">2</td>
<td align="left">-31.621</td>
<td align="left">-23.535</td>
<td align="left">-19.923</td>
</tr>
<tr class="odd">
<td align="left">3</td>
<td align="left">-41.064</td>
<td align="left">-32.296</td>
<td align="left">-28.399</td>
</tr>
<tr class="even">
<td align="left">4</td>
<td align="left">-48.501</td>
<td align="left">-40.442</td>
<td align="left">-36.592</td>
</tr>
<tr class="odd">
<td align="left">5</td>
<td align="left">-58.383</td>
<td align="left">-48.617</td>
<td align="left">-44.111</td>
</tr>
<tr class="even">
<td align="left">6</td>
<td align="left">-66.978</td>
<td align="left">-57.040</td>
<td align="left">-52.312</td>
</tr>
</tbody>
</table>
<p>And so for our above results we look at m = 2, because we have two common components. We reject the null at the .05 percent level, but do not reject at the .01 percent level. Our test on the common components has a critical value of -2.86 at the .05 percent level. For our example above we reject the null and assume stationarity. Below we repeat this process for aggregates two and three.</p>
<pre class="sourceCode r"><code class="sourceCode r">agg2<span class="fl">.04</span> &lt;-<span class="st"> </span><span class="kw">panic04</span>(NIPAagg2,<span class="dv">9</span>,<span class="dv">7</span>,<span class="dv">8</span>)</code></pre>
<br>
<div id="aggregate-two-results-from-panic-2004" class="section level3">
<h3>Aggregate Two Results from PANIC 2004</h3>
<table>
<thead>
<tr class="header">
<th align="left">Test</th>
<th align="left">Values</th>
<th align="left"></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Pooled Demeaned</td>
<td align="left">611.71868977349</td>
<td align="left">38.8866151821883</td>
</tr>
<tr class="even">
<td align="left">Pooled Idiosyncratic</td>
<td align="left">522.753968510507</td>
<td align="left">32.2555763707432</td>
</tr>
<tr class="odd">
<td align="left">Pooled Cointegration test</td>
<td align="left">490.814016498057</td>
<td align="left">29.8749129074792</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">Common Test</th>
</tr>
</thead>
<br>
<tbody>
<tr class="odd">
<td align="right">-6.282</td>
</tr>
<tr class="even">
<td align="right">-5.915</td>
</tr>
<tr class="odd">
<td align="right">-4.684</td>
</tr>
</tbody>
</table>
<pre class="sourceCode r"><code class="sourceCode r">agg3<span class="fl">.04</span> &lt;-<span class="st"> </span><span class="kw">panic04</span>(NIPAagg3,<span class="dv">5</span>,<span class="dv">7</span>,<span class="dv">3</span>)</code></pre>
</div>
<div id="aggregate-three-results-from-panic-2004" class="section level3">

<br>
<h3>Aggregate Three Results from PANIC 2004</h3>
<table>
<thead>
<tr class="header">
<th align="left">Test</th>
<th align="left">Values</th>
<th align="left"></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Pooled Demeaned</td>
<td align="left">2115.1699605466</td>
<td align="left">73.452641227304</td>
</tr>
<tr class="even">
<td align="left">Pooled Idiosyncratic</td>
<td align="left">1757.4869117784</td>
<td align="left">58.9466781059138</td>
</tr>
<tr class="odd">
<td align="left">Pooled Cointegration test</td>
<td align="left">2799.94347308076</td>
<td align="left">101.223874316303</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">Common Test</th>
</tr>
</thead><br>

<tbody>
<tr class="odd">
<td align="right">-5.936</td>
</tr>
<tr class="even">
<td align="right">-6.874</td>
</tr>
<tr class="odd">
<td align="right">-7.459</td>
</tr>
<tr class="even">
<td align="right">-7.442</td>
</tr>
<tr class="odd">
<td align="right">-6.794</td>
</tr>
</tbody>
</table>
<br>
<div id="PANIC 2010" class="section level2">
<h2>PANIC 2010</h2>
<p>In 2010 Bai and Ng released two new tests. One test estimates the pooled autoregressive coefficient, and one uses a sample moment in order to account for structural breaks. The estimate of the pooled autoregressive coefficient is based on Moon and Perron and from here on called MP. This test has three different models dubbed A, B, and C.</p>
<p>Model C assumes an incidental trend model as well as a fixed effect, Model B imposes a fixed effect, and Model A assumes no incendental trend or fixed effect. These tests are are asymptotically normal and reject our null hypothesis of nonstatinarity at postive or negative 1.96.</p>
<p>The function <code>panic10()</code> also includes a pooled autoregressive test that is based on a bias corrected pooled autoregressive coefficient for the idiosyncratic errors estimated by PANIC. This test is asymptotically normal and based on a demeaned data generating process (DGP).</p>
<p>The test that accounts for structural breaks is known as the PMSB test as it is a panel version of the Sargan-Bhargava test (MSB). An interesting thing to note about this test is the the critival value is degenerative. This means that instead of rejecting the null of stationarity after we go past a critical value we reject the null if we go below a critical value.</p>
<p>The function <code>panic10()</code> contains a parameter demean. When this is set to true the function using a data generating process (DGP) that demeans the data and only runs model C of the MP tests, the pooled tests, PMSB, and the LM test from original PANIC (2004).</p>
<p>Setting this parameter to false runs a DGP that does not demean the data and returns model A and B of the MP test, PMSB, and the pooled ADF test of PANIC 2004. For each test you receive two test statistics. As common with tests of nonstationarity, we must reject both test statistics in order to conclude stationarity.</p>
<pre class="sourceCode r"><code class="sourceCode r">agg1<span class="fl">.10</span>.d &lt;-<span class="st"> </span><span class="kw">panic10</span>(NIPAagg1,<span class="dv">12</span>,<span class="dv">7</span>,<span class="dv">7</span>,<span class="ot">TRUE</span>)</code></pre>
<br>
</div>
<div id="aggregate-one-results-from-panic-2010-demeaned-tests" class="section level3">
<h3>Aggregate One Results from PANIC 2010 Demeaned Tests</h3>
<table>
<thead>
<tr class="header">
<th align="left">Pool Test</th>
<th align="left">P</th>
<th align="left">MP Test</th>
<th align="left">Model C</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Pa</td>
<td align="left">2.67946018164147</td>
<td align="left">ta</td>
<td align="left">-3.76959077124406</td>
</tr>
<tr class="even">
<td align="left">Pb</td>
<td align="left">4.23816556345715</td>
<td align="left">tb</td>
<td align="left">-2.94085466263801</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">PMSB</th>
<th align="right">rho1</th>
<th align="right">04 Pool LM</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="right">5.076</td>
<td align="right">0.9962</td>
<td align="right">-1.199</td>
</tr>
</tbody>
</table>
<p>As an example, for the demeaned tests above, we do not reject the null for the PMSB test, but we do reject for MP model C test and the pooled test. However, for PANIC 2004 we do not reject the null. This is most likely due to the fact the the LM does not take into account the structural shift in the data. Below are the results for aggregates two and three as well as the asymptotic critical percentiles for the PMSB. I was unable to find the critical values for Bai and Ng’s 2010 test, so we use the critical values from Stock (1990) for the MSB test.</p>
<div id="asymptotic-critical-percentiles-for-the-pmsb" class="section level4">
<h4>Asymptotic critical percentiles for the PMSB</h4>
<table>
<thead>
<tr class="header">
<th align="left">Percentile</th>
<th align="left">Demeaned</th>
<th align="left">Detrended</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">.025</td>
<td align="left">.17405</td>
<td align="left">.015250</td>
</tr>
<tr class="even">
<td align="left">.05</td>
<td align="left">.19144</td>
<td align="left">.16449</td>
</tr>
<tr class="odd">
<td align="left">.10</td>
<td align="left">.21426</td>
<td align="left">.18050</td>
</tr>
</tbody>
</table>
<pre class="sourceCode r"><code class="sourceCode r">agg2<span class="fl">.10</span>.d &lt;-<span class="st"> </span><span class="kw">panic10</span>(NIPAagg2,<span class="dv">12</span>,<span class="dv">7</span>,<span class="dv">7</span>,<span class="ot">TRUE</span>)</code></pre>
</div>
</div>
<div id="aggregate-two-results-from-panic-2010-demeaned-tests" class="section level3">
<h3>Aggregate Two Results from PANIC 2010 Demeaned Tests</h3>
<table>
<thead>
<tr class="header">
<th align="left">Pool Test</th>
<th align="left">P</th>
<th align="left">MP Test</th>
<th align="left">Model C</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Pa</td>
<td align="left">-25.8547458418636</td>
<td align="left">ta</td>
<td align="left">-2.26642977540598</td>
</tr>
<tr class="even">
<td align="left">Pb</td>
<td align="left">-10.3350902614155</td>
<td align="left">tb</td>
<td align="left">-1.10444796408497</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">PMSB</th>
<th align="right">rho1</th>
<th align="right">04 Pool LM</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="right">-4.069</td>
<td align="right">0.9985</td>
<td align="right">27.98</td>
</tr>
</tbody>
</table>
<pre class="sourceCode r"><code class="sourceCode r">agg3<span class="fl">.10</span>.d &lt;-<span class="st"> </span><span class="kw">panic10</span>(NIPAagg3,<span class="dv">12</span>,<span class="dv">7</span>,<span class="dv">8</span>,<span class="ot">TRUE</span>)</code></pre>
<br>
</div>
<div id="aggregate-three-results-from-panic-2010-demeaned-tests" class="section level3">
<h3>Aggregate Three Results from PANIC 2010 Demeaned Tests</h3>
<table>
<thead>
<tr class="header">
<th align="left">Pool Test</th>
<th align="left">P</th>
<th align="left">MP Test</th>
<th align="left">Model C</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Pa</td>
<td align="left">-36.7995444340426</td>
<td align="left">ta</td>
<td align="left">-3.4444255000788</td>
</tr>
<tr class="even">
<td align="left">Pb</td>
<td align="left">-15.0178637121261</td>
<td align="left">tb</td>
<td align="left">-1.58906392647526</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">PMSB</th>
<th align="right">rho1</th>
<th align="right">04 Pool LM</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="right">-6.039</td>
<td align="right">0.9985</td>
<td align="right">52.06</td>
</tr>
</tbody>
</table>
<pre class="sourceCode r"><code class="sourceCode r">agg1<span class="fl">.10</span>.nd &lt;-<span class="st"> </span><span class="kw">panic10</span>(NIPAagg1,<span class="dv">12</span>,<span class="dv">7</span>,<span class="dv">8</span>,<span class="ot">FALSE</span>)</code></pre>
<br>
</div>
<div id="aggregate-one-results-from-panic-2010-non-demeaned-tests" class="section level3">
<h3>Aggregate One Results from PANIC 2010 Non-Demeaned Tests</h3>
<table>
<thead>
<tr class="header">
<th align="left">MP</th>
<th align="left">Model A</th>
<th align="left">Model B</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">ta</td>
<td align="left">-18.6986081207265</td>
<td align="left">0.496952725573856</td>
</tr>
<tr class="even">
<td align="left">tb</td>
<td align="left">-5.83235690939432</td>
<td align="left">0.242043809710246</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">PMSB</th>
<th align="right">rho1</th>
<th align="right">04 Pool ADF</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="right">-2.088</td>
<td align="right">1</td>
<td align="right">14.97</td>
</tr>
</tbody>
</table>
<p>Above are the results of PANIC 2010’s non-demeaned DGP for aggregate one. We reject for the PMSB test and MP test Model A, and pooled ADF test for PANIC 2004. However, we do not reject for model B.</p>
<pre class="sourceCode r"><code class="sourceCode r">agg2<span class="fl">.10</span>.nd &lt;-<span class="st"> </span><span class="kw">panic10</span>(NIPAagg2,<span class="dv">12</span>,<span class="dv">7</span>,<span class="dv">8</span>,<span class="ot">FALSE</span>)</code></pre>
<br>
</div>
<div id="aggregate-two-results-from-panic-2010-non-demeaned-tests" class="section level3">
<h3>Aggregate Two Results from PANIC 2010 Non-Demeaned Tests</h3>
<table>
<thead>
<tr class="header">
<th align="left">MP</th>
<th align="left">Model A</th>
<th align="left">Model B</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">ta</td>
<td align="left">-41.6496402167829</td>
<td align="left">-0.687013376283987</td>
</tr>
<tr class="even">
<td align="left">tb</td>
<td align="left">-11.6726242443272</td>
<td align="left">-0.243108562817226</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">PMSB</th>
<th align="right">rho1</th>
<th align="right">04 Pool ADF</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="right">-3.753</td>
<td align="right">0.9996</td>
<td align="right">30.84</td>
</tr>
</tbody>
</table>
<pre class="sourceCode r"><code class="sourceCode r">agg3<span class="fl">.10</span>.nd &lt;-<span class="st"> </span><span class="kw">panic10</span>(NIPAagg3,<span class="dv">12</span>,<span class="dv">7</span>,<span class="dv">8</span>,<span class="ot">FALSE</span>)</code></pre>
<br>
</div>
<div id="aggregate-three-results-from-panic-2010-non-demeaned-tests" class="section level3">
<h3>Aggregate Three Results from PANIC 2010 Non-Demeaned Tests</h3>
<table>
<thead>
<tr class="header">
<th align="left">MP</th>
<th align="left">Model A</th>
<th align="left">Model B</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">ta</td>
<td align="left">-55.4162521481366</td>
<td align="left">-2.29876504766966</td>
</tr>
<tr class="even">
<td align="left">tb</td>
<td align="left">-15.7271993582764</td>
<td align="left">-0.714690391494631</td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr class="header">
<th align="right">PMSB</th>
<th align="right">rho1</th>
<th align="right">04 Pool ADF</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="right">-5.146</td>
<td align="right">0.9991</td>
<td align="right">57.72</td>
</tr>
</tbody>
</table>
</div>
</div>
<div id="interpreting-results" class="section level2">
<h2>Interpreting Results</h2>
<p>What does this mean? All of these tests are on the idiosyncratic component so can only tell us whether or not nonstationarity lies outside of the common component. It is important to run <code>panic04()</code> in order to test whether or not the common compoenents are nonstationary.</p>
<br>
</div>
<div id="mcmc-functions-for-panic-2004" class="section level2">
<h2>MCMC functions for PANIC 2004</h2>
<p>One thing we may be curious about is the distribution of each of our test statistics. For example, since we are studying aggregation bias, if the probability of rejecting the null aggregate one is much higher than for aggregate two or three this may be a good indicator as to whether aggregation bias exists within the data. To find these distributions we perform an MCMC technique known as gibbs sampling.</p>
<p>Gibbs sampling is a Markov chain Monte Carlo algorithm for obtaining a sequence of observations which are approximated, for our case, from a inverse gamma distribution. We use this technique to derive the marginal distribution for each test statistic as a means of statistical inference.</p>
<p>To ensure stationarity of our markov chain and independence of resamples during our Gibbs process, we burn 50000 chains before starting the process of gathering samples (mcmc=100000). In addition, we thin the samples by only taking every tenth sample. In the below code, seed specifies where we start in R’s random number generator. lambda.start is the starting values for the factor loading matrix lambda. psi.start is the starting values for the uniqueness. l0 is the means of the independent normal prior on the factor loadings. L0 is the precisions (inverse variances) of the independent normal prior on the factor loadings. For the rest of the these paramater specifications please see the help file for MCMCpack’s <code>MCMCfactanal()</code> function.</p>
<pre class="sourceCode r"><code class="sourceCode r">mcmcagg1<span class="fl">.04</span> &lt;-<span class="st"> </span><span class="kw">MCMCpanic04</span>(NIPAagg1, <span class="dv">9</span>, <span class="dv">7</span>, <span class="dv">8</span>, <span class="dt">burn =</span> <span class="dv">50000</span>, <span class="dt">mcmc =</span> <span class="dv">100000</span>, <span class="dt">thin =</span> <span class="dv">10</span>,
<span class="dt">verbose =</span> <span class="dv">0</span>,<span class="dt">seed =</span> <span class="ot">NA</span>, <span class="dt">lambda.start =</span> <span class="ot">NA</span>, <span class="dt">psi.start =</span> <span class="ot">NA</span>,
<span class="dt">l0 =</span> <span class="dv">0</span>, <span class="dt">L0 =</span> <span class="dv">0</span>, <span class="dt">a0 =</span> <span class="fl">0.001</span>, <span class="dt">b0 =</span> <span class="fl">0.001</span>, <span class="dt">std.var =</span> <span class="ot">TRUE</span>)</code></pre>
<pre class="sourceCode r"><code class="sourceCode r">mcmcagg2<span class="fl">.04</span> &lt;-<span class="st"> </span><span class="kw">MCMCpanic04</span>(NIPAagg2, <span class="dv">9</span>, <span class="dv">7</span>, <span class="dv">8</span>, <span class="dt">burn =</span> <span class="dv">50000</span>, <span class="dt">mcmc =</span> <span class="dv">100000</span>, <span class="dt">thin =</span> <span class="dv">10</span>,
<span class="dt">verbose =</span> <span class="dv">0</span>,<span class="dt">seed =</span> <span class="ot">NA</span>, <span class="dt">lambda.start =</span> <span class="ot">NA</span>, <span class="dt">psi.start =</span> <span class="ot">NA</span>,
<span class="dt">l0 =</span> <span class="dv">0</span>, <span class="dt">L0 =</span> <span class="dv">0</span>, <span class="dt">a0 =</span> <span class="fl">0.001</span>, <span class="dt">b0 =</span> <span class="fl">0.001</span>, <span class="dt">std.var =</span> <span class="ot">TRUE</span>)</code></pre>
<p>With large datasets caution should be used on the number of variables allowed in the factor model. A large number can cause the function to run extremely slow and be memory intensive. We thin twice as much for our third aggregate in order to avoid errors. Currently (October 19th, 2014) my laptops 8GB’s of RAM is not sufficient to perform the tests on the third aggregate. We can see what the function would look like here.</p>
<pre class="sourceCode r"><code class="sourceCode r">mcmcagg3<span class="fl">.04</span> &lt;-<span class="st"> </span><span class="kw">MCMCpanic04</span>(NIPAagg3, <span class="dv">9</span>, <span class="dv">7</span>, <span class="dv">8</span>, <span class="dt">burn =</span> <span class="dv">80000</span>, <span class="dt">mcmc =</span> <span class="dv">100000</span>, <span class="dt">thin =</span> <span class="dv">25</span>,
<span class="dt">verbose =</span> <span class="dv">0</span>,<span class="dt">seed =</span> <span class="ot">NA</span>, <span class="dt">lambda.start =</span> <span class="ot">NA</span>, <span class="dt">psi.start =</span> <span class="ot">NA</span>,
<span class="dt">l0 =</span> <span class="dv">0</span>, <span class="dt">L0 =</span> <span class="dv">0</span>, <span class="dt">a0 =</span> <span class="fl">0.001</span>, <span class="dt">b0 =</span> <span class="fl">0.001</span>, <span class="dt">std.var =</span> <span class="ot">TRUE</span>)</code></pre>
<p>After running aggregates one and two we receive the test statistics for each chain of the MCMC. turning these back into mcmc objects allows us to use <code>the coda packages built in functions for analyzing markov chains. We use the</code>summary()` function from the coda package for MCMCs. The second list of this function gives us the quantiles for each chain.</p>
<pre class="sourceCode r"><code class="sourceCode r">adf.mcmc1 &lt;-<span class="st"> </span><span class="kw">as.mcmc</span>(mcmcagg1<span class="fl">.04</span>$adf.mcmc)
adf.mcmc2 &lt;-<span class="st"> </span><span class="kw">as.mcmc</span>(mcmcagg2<span class="fl">.04</span>$adf.mcmc)



<span class="kw">summary</span>(adf.mcmc1)[[<span class="dv">2</span>]]</code></pre>
<pre><code>##            2.5%     25%     50%     75%   97.5%
## adf50a  125.231 125.231 125.231 125.231 125.231
## adf50b   14.611  14.611  14.611  14.611  14.611
## adf30a   40.492  73.013  93.852 114.141 146.481
## adf30b    2.380   7.074  10.082  13.011  17.679
## Common1  -4.555  -3.297  -2.803  -2.388  -1.596
## Common2  -4.503  -3.297  -2.797  -2.385  -1.601</code></pre>
<pre class="sourceCode r"><code class="sourceCode r"><span class="kw">summary</span>(adf.mcmc2)[[<span class="dv">2</span>]]</code></pre>
<pre><code>##           2.5%     25%     50%     75%   97.5%
## adf50a 601.745 601.745 601.745 601.745 601.745
## adf50b  38.143  38.143  38.143  38.143  38.143
## adf30a 424.355 488.003 515.543 541.600 581.584
## adf30b  24.921  29.665  31.718  33.660  36.641
##         -6.085  -4.534  -3.790  -3.246  -2.480
##         -5.668  -3.917  -3.373  -3.032  -2.436
##         -6.162  -4.491  -3.683  -3.229  -2.566</code></pre>
<p>Investigating the quantiles for each test statistic gives us the critical value at each. for adf50a and b the test statistic holds as in bai and ng (2004) and the value is the same for each quantile. For ADF30a and b we see the quantiles for each distribution are very different. Similarly, for each of the common components aggregate one appears to have a much higher chance of rejecting the test statistic.</p>
<pre class="sourceCode r"><code class="sourceCode r"><span class="kw">library</span>(ggplot2)
<span class="kw">library</span>(reshape2)

melt.adf1.mcmc &lt;-<span class="st"> </span><span class="kw">melt</span>(mcmcagg1<span class="fl">.04</span>$adf.mcmc[,<span class="dv">5</span>:<span class="dv">6</span>])</code></pre>
<pre><code>## No id variables; using all as measure variables</code></pre>
<pre class="sourceCode r"><code class="sourceCode r">adf.density1 &lt;-<span class="st"> </span><span class="kw">ggplot</span>(<span class="dt">data =</span> melt.adf1.mcmc, <span class="kw">aes</span>(<span class="dt">x=</span>value)) +<span class="st"> </span><span class="kw">geom_density</span>(<span class="kw">aes</span>(<span class="dt">fill=</span>variable), <span class="dt">alpha =</span> <span class="fl">0.4</span>)+<span class="kw">geom_vline</span>(<span class="dt">xintercept=</span>-<span class="fl">2.86</span>)


adf.density1</code></pre>
<p></p>
<p>At the bottom of this page are graphical representations of the probability distributions of our common tests for aggregate 1 and 2, respectively. This is a nice feature of MCMC functions as we can graphically display what the probability of rejecting our critical value (black line) for each component of each aggregate. It’s pretty clear that aggregate 1 is much less likely to reject our null hypotheis, while aggregate two is much more likely.</p>
<pre><code>## No id variables; using all as measure variables</code></pre>
<p></p>
<p>Now we run the MCMC version of PANIC10’s demeaned test statistics. Due to computational constraints we cannot currently run aggregate 3.</p>
<pre class="sourceCode r"><code class="sourceCode r">mcmcagg1.10nd&lt;-<span class="st"> </span><span class="kw">MCMCpanic10</span>(NIPAagg1, <span class="dv">9</span>, <span class="dv">7</span>, <span class="dv">8</span>, <span class="dt">burn =</span> <span class="dv">50000</span>, <span class="dt">mcmc =</span> <span class="dv">100000</span>, <span class="dt">thin =</span> <span class="dv">10</span>,
               <span class="dt">verbose =</span> <span class="dv">0</span>,<span class="dt">seed =</span> <span class="ot">NA</span>, <span class="dt">lambda.start =</span> <span class="ot">NA</span>, <span class="dt">psi.start =</span> <span class="ot">NA</span>,
               <span class="dt">l0 =</span> <span class="dv">0</span>, <span class="dt">L0 =</span> <span class="dv">0</span>, <span class="dt">a0 =</span> <span class="fl">0.001</span>, <span class="dt">b0 =</span> <span class="fl">0.001</span>, <span class="dt">std.var =</span> <span class="ot">TRUE</span>,<span class="dt">demean=</span><span class="ot">FALSE</span>)</code></pre>
<pre class="sourceCode r"><code class="sourceCode r">mcmcagg2.10nd&lt;-<span class="st"> </span><span class="kw">MCMCpanic10</span>(NIPAagg2, <span class="dv">9</span>, <span class="dv">7</span>, <span class="dv">8</span>, <span class="dt">burn =</span> <span class="dv">50000</span>, <span class="dt">mcmc =</span> <span class="dv">100000</span>, <span class="dt">thin =</span> <span class="dv">10</span>,
               <span class="dt">verbose =</span> <span class="dv">0</span>,<span class="dt">seed =</span> <span class="ot">NA</span>, <span class="dt">lambda.start =</span> <span class="ot">NA</span>, <span class="dt">psi.start =</span> <span class="ot">NA</span>,
               <span class="dt">l0 =</span> <span class="dv">0</span>, <span class="dt">L0 =</span> <span class="dv">0</span>, <span class="dt">a0 =</span> <span class="fl">0.001</span>, <span class="dt">b0 =</span> <span class="fl">0.001</span>, <span class="dt">std.var =</span> <span class="ot">TRUE</span>,<span class="dt">demean=</span><span class="ot">FALSE</span>)</code></pre>
<pre class="sourceCode r"><code class="sourceCode r">mcmcagg3.10nd&lt;-<span class="st"> </span><span class="kw">MCMCpanic10</span>(NIPAagg3, <span class="dv">9</span>, <span class="dv">7</span>, <span class="dv">8</span>, <span class="dt">burn =</span> <span class="dv">80000</span>, <span class="dt">mcmc =</span> <span class="dv">100000</span>, <span class="dt">thin =</span> <span class="dv">20</span>,
               <span class="dt">verbose =</span> <span class="dv">0</span>,<span class="dt">seed =</span> <span class="ot">NA</span>, <span class="dt">lambda.start =</span> <span class="ot">NA</span>, <span class="dt">psi.start =</span> <span class="ot">NA</span>,
               <span class="dt">l0 =</span> <span class="dv">0</span>, <span class="dt">L0 =</span> <span class="dv">0</span>, <span class="dt">a0 =</span> <span class="fl">0.001</span>, <span class="dt">b0 =</span> <span class="fl">0.001</span>, <span class="dt">std.var =</span> <span class="ot">TRUE</span>,<span class="dt">demean=</span><span class="ot">FALSE</span>)</code></pre>
<p>Similar to PANIC04’s MCMC function we can turn our results into mcmc objects and run the summary function from CODA to get the quantiles for each.</p>
<pre class="sourceCode r"><code class="sourceCode r">adf.mcmc1.10nd &lt;-<span class="st"> </span><span class="kw">as.mcmc</span>(mcmcagg1.10nd)
adf.mcmc2.10nd &lt;-<span class="st"> </span><span class="kw">as.mcmc</span>(mcmcagg2.10nd)




<span class="kw">summary</span>(adf.mcmc1.10nd)[[<span class="dv">2</span>]]</code></pre>
<pre><code>##                 2.5%       25%      50%       75%     97.5%
## model A ta  -25.6086  -15.4765  -10.421   -6.3613   -1.6982
## model A tb   -6.8383   -5.1564   -4.127   -3.0915   -1.2256
## model B ta -693.1939 -487.0977 -356.294 -235.6158 -100.5458
## model B tb  -23.1988  -18.2119  -15.855  -13.5050   -8.9987
## PMSB         -2.1865   -1.9880   -1.858   -1.6737   -0.9920
## rho           0.2986    0.4648    0.588    0.7226    0.8773</code></pre>
<pre class="sourceCode r"><code class="sourceCode r"><span class="kw">summary</span>(adf.mcmc2.10nd)[[<span class="dv">2</span>]]</code></pre>
<pre><code>##                 2.5%       25%      50%       75%     97.5%
## model A ta  -42.4917  -37.0618  -33.266  -29.6033  -21.5014
## model A tb   -8.8367   -8.1918   -7.735   -7.2605   -6.0665
## model B ta -769.2484 -577.6176 -492.919 -419.5287 -296.5864
## model B tb  -37.6510  -31.3923  -28.251  -24.8387  -17.5479
## PMSB         -2.2558   -2.1515   -2.098   -2.0368   -1.8725
## rho           0.4969    0.5987    0.643    0.6815    0.7324</code></pre>
<p>Below are the probability distributions for the PMSB test.</p>
<pre class="sourceCode r"><code class="sourceCode r">PMSB.test &lt;-<span class="st"> </span><span class="kw">cbind</span>(mcmcagg1.10nd[,<span class="dv">5</span>],mcmcagg2.10nd[,<span class="dv">5</span>])
<span class="kw">colnames</span>(PMSB.test) &lt;-<span class="st"> </span><span class="kw">c</span>(<span class="st">&quot;Agg1 PMSB&quot;</span>,<span class="st">&quot;Agg2 PMSB&quot;</span>)

melt.adf1.mcmc10 &lt;-<span class="st"> </span><span class="kw">melt</span>(PMSB.test)



adf.density1<span class="fl">.10</span> &lt;-<span class="st"> </span><span class="kw">ggplot</span>(<span class="dt">data =</span>melt.adf1.mcmc10, <span class="kw">aes</span>(<span class="dt">x=</span>value)) +<span class="st"> </span><span class="kw">geom_density</span>(<span class="kw">aes</span>(<span class="dt">fill=</span>Var2),<span class="dt">alpha =</span> <span class="fl">0.4</span>)

adf.density1<span class="fl">.10</span></code></pre>

</div>
<div class="footnotes">
<hr />
<ol>
<li id="fn1"><p>T = 660<a href="#fnref1">↩</a></p></li>
<li id="fn2"><p>X-13 is a software program available from the U.S. Census Bureau that seasonally adjusts multiple time series using X-13ARIMA-SEATS process<a href="#fnref2">↩</a></p></li>
</ol>
</div>



<!-- dynamically load mathjax for compatibility with self-contained -->
<script>
  (function () {
    var script = document.createElement("script");
    script.type = "text/javascript";
    script.src  = "https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML";
    document.getElementsByTagName("head")[0].appendChild(script);
  })();
</script>

</body>
</html>
`
![](https://static.squarespace.com/static/53dc912de4b05be42a8acc61/53de9ae5e4b06cbe0712238c/5445df5ae4b0a530e1f9fb47/1413865306678/Common1.png?format=1500w)

![](https://static.squarespace.com/static/53dc912de4b05be42a8acc61/53de9ae5e4b06cbe0712238c/5445df5ee4b01a543eeae1cc/1413865310491/Common2.png?format=1500w)

![](http://static.squarespace.com/static/53dc912de4b05be42a8acc61/53de9ae5e4b06cbe0712238c/5445df62e4b01a543eeae1d9/1413865314604/PMSBgraph.png)