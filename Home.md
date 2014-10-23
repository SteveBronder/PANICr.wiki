` <!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">

<head>

<meta charset="utf-8">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<meta name="generator" content="pandoc" />

<meta name="author" content="Steve Bronder" />

<meta name="date" content="2014-10-21" />

<title>Panel Analysis of Nonstationarity in Idiosyncratic and Common Components</title>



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
<p><img src="data:image/png;base64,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" title="plot of chunk density041" alt="plot of chunk density041" style="display: block; margin: auto;" /></p>
<p>Above and below are graphical representations of the probability distributions of our common tests for aggregate 1 and 2, respectively. This is a nice feature of MCMC functions as we can graphically display what the probability of rejecting our critical value (black line) for each component of each aggregate. It’s pretty clear that aggregate 1 is much less likely to reject our null hypotheis, while aggregate two is much more likely.</p>
<pre><code>## No id variables; using all as measure variables</code></pre>
<p><img src="data:image/png;base64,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" title="plot of chunk cadf42" alt="plot of chunk cadf42" style="display: block; margin: auto;" /></p>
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
<p><img src="data:image/png;base64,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" title="plot of chunk density101" alt="plot of chunk density101" style="display: block; margin: auto;" /></p>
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