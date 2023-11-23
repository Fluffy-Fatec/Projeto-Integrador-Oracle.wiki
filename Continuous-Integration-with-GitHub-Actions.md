<h2>Continuous Integration</h2>

<p>This GitHub Actions workflow automates continuous integration for the application. The workflow is triggered on push or pull requests to the "main" or "develop" branch.</p>

<h3>GitHub Actions Configuration</h3>

<p><strong>Triggering Events:</strong></p>
<ul>
  <li>Push to the "main" or "develop" branch</li>
  <li>Pull request to the "main" or "develop" branch</li>
</ul>

<h3>Workflow Steps</h3>

<ol>
  <li><strong>Code Checkout</strong></li>
  <p>Utilizes the actions/checkout@v3 action to fetch the repository code.</p>

  <li><strong>Java JDK 11 Environment Setup</strong></li>
  <p>Utilizes the actions/setup-java@v3 action to configure the environment with Java JDK 11 from the 'temurin' distribution.</p>

  <li><strong>Maven Dependencies Caching</strong></li>
  <p>Utilizes the actions/cache@v2 action to cache Maven dependencies, speeding up future builds.</p>

  <li><strong>Project Compilation with Maven</strong></li>
  <p>Executes the command <code>mvn -B package --file backend/pom.xml</code> to compile the project using Maven.</p>

  <li><strong>Automated Test Execution</strong></li>
  <p>Executes the command <code>mvn test --file backend/pom.xml</code> to perform automated tests.</p>
</ol>
