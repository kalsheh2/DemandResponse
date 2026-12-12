# Multi-Period Demand Response

Numerical case studies and an interactive simulator for the Stackelberg game between utility companies and consumers in the references below.

- **`CaseStudies.ipynb`**: the model, the closed-form equilibrium, the EcoGrid EU and Dutch pilot case studies, the influence of the number of periods, and the distributed price-update algorithm. Needs Python 3 with NumPy and Matplotlib; running it also saves each figure as a PDF.
- **`webapp/index.html`**: a single-file web app for the same model. Open it in a browser to change the market setup (consumers, companies, budgets, hourly supply), compare equilibrium prices against the pilot tariffs, and watch the distributed algorithm converge.

## References

K. Alshehri, J. Liu, X. Chen, and T. Başar. A Stackelberg game for multi-period demand response management in the smart grid. Proc. 54th IEEE Conference on Decision and Control (CDC'15, Dec 15-18, 2015; Osaka, Japan), pp. 5889-5894.

K. Alshehri, J. Liu, X. Chen, and T. Başar. A Game-Theoretic Method for Multi-Period Demand Response: Revenue Maximization, Power Allocation, and Asymptotic Behavior. https://arxiv.org/abs/1710.00145
