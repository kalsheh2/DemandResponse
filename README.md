# Multi-Period Demand Response

Numerical case studies and an interactive simulator for the Stackelberg game between utility companies and consumers in the references below.

**[Open the web app](https://kalsheh2.github.io/DemandResponse/webapp/)**

- **`CaseStudies.ipynb`**: the model, the closed-form equilibrium, the EcoGrid EU and Dutch pilot case studies, the influence of the number of periods, and the distributed price-update algorithm. Needs Python 3 with NumPy and Matplotlib; running it also saves each figure as a PDF.
- **`webapp/index.html`**: a single-file web app for the same model, [live here](https://kalsheh2.github.io/DemandResponse/webapp/). Open it to change the market setup (consumers, companies, budgets, hourly supply), compare equilibrium prices against the pilot tariffs, see how prices, revenue and consumer utility change as the day is split into 1 to 50 periods, and watch the distributed algorithm converge.

## References

K. Alshehri, J. Liu, X. Chen, and T. Başar. A Stackelberg game for multi-period demand response management in the smart grid. Proc. 54th IEEE Conference on Decision and Control (CDC'15, Dec 15-18, 2015; Osaka, Japan), pp. 5889-5894.

K. Alshehri, J. Liu, X. Chen, and T. Başar. A Game-Theoretic Method for Multi-Period Demand Response: Revenue Maximization, Power Allocation, and Asymptotic Behavior. https://arxiv.org/abs/1710.00145
