<h1>TrimbleCars Application</h1>
<p><strong>TrimbleCars</strong> is a car leasing application designed to cater to three types of users: <strong>Admin</strong>, <strong>Customer</strong>, and <strong>Owner</strong>. This application provides robust features for car management, leasing, and tracking lease history.</p>
<h2>Features</h2>
<ul>
<li><strong>Car Management</strong>:
<ul>
<li>Register cars by Admin or Owners.</li>
<li>Update car status.</li>
<li>View cars owned by a user.</li>
<li>Fetch all available or leased cars.</li>
</ul>
</li>
<li><strong>Lease Management</strong>:
<ul>
<li>Start and end leases.</li>
<li>Fetch lease history for individual users or all users.</li>
<li>Export lease history as a PDF.</li>
</ul>
</li>
<li><strong>User Management</strong>:
<ul>
<li>View all registered users (Admin-only).</li>
</ul>
</li>
</ul>
<hr />
<h2>Table of Contents</h2>
<ul>
<li><a href="#features">Features</a></li>
<li><a href="#system-roles">System Roles</a></li>
<li><a href="#api-endpoints">API Endpoints</a></li>
<li><a href="#technologies-used">Technologies Used</a></li>
<li><a href="#setup-instructions">Setup Instructions</a></li>
</ul>
<hr />
<h2>System Roles</h2>
<ol>
<li>
<p><strong>Admin</strong>:</p>
<ul>
<li>Full access to manage users, cars, and leases.</li>
<li>Ability to register cars on behalf of owners.</li>
<li>Ability to start and end lease on behalf of customer.</li>
<li>Can fetch or export all lease history.</li>
</ul>
</li>
<li>
<p><strong>Owner</strong>:</p>
<ul>
<li>Manage cars they own.</li>
<li>Register new cars under their ownership.</li>
<li>View cars they have listed.</li>
</ul>
</li>
<li>
<p><strong>Customer</strong>:</p>
<ul>
<li>Lease available cars.</li>
<li>View their lease history.</li>
<li>Export their lease history as a PDF.</li>
</ul>
</li>
</ol>
<hr />
<h2>API Endpoints</h2>
<h3><strong>Car Management</strong></h3>
<p>
| HTTP Method | Endpoint                       | Roles               | Description                                      |
|-------------|--------------------------------|---------------------|--------------------------------------------------|
| POST        | <code>/cars/register</code>              | Admin, Owner        | Register a new car.                             |
| PUT         | <code>/cars/update</code>                | Admin, Owner        | Update the status of a car.                     |
| GET         | <code>/cars/getAllCars</code>            | Admin               | Fetch a list of all registered cars.            |
| GET         | <code>/cars/getCarsByOwner</code>        | Admin, Owner        | Fetch cars owned by the authenticated user.     |
| GET         | <code>/cars/getAvailableCars</code>      | All Users           | Fetch all available cars for leasing.           |
| GET         | <code>/cars/getLeasedCars</code>         | All Users           | Fetch all currently leased cars.                |</p>
<hr />
<h3><strong>Lease Management</strong></h3>
<p>
| HTTP Method | Endpoint                       | Roles               | Description                                      |
|-------------|--------------------------------|---------------------|--------------------------------------------------|
| POST        | <code>/lease/startLease</code>           | Admin, Customer     | Start a lease for a car.                        |
| POST        | <code>/lease/endLease</code>             | Admin, Customer     | End a lease for a car.                          |
| GET         | <code>/lease/getLease</code>             | Admin               | Fetch lease details by ID.                      |
| GET         | <code>/lease/getAllHistory</code>        | Admin, Customer     | Fetch lease history for the user or all users.  |
| GET         | <code>/lease/getAllHistoryAsPDF</code>   | Admin, Customer     | Export lease history as a PDF file.             |</p>
<hr />
<h3><strong>User Management</strong></h3>
<h2>| HTTP Method | Endpoint                       | Roles               | Description                                      |
|-------------|--------------------------------|---------------------|--------------------------------------------------|
| GET         | <code>/user/getAllUsers</code>            | Admin               | Fetch all registered users.                      |
| PUT         | <code>/auth/updateRole</code>             | All Users           | Update your role to customer or user             |</h2>
<h2>Technologies Used</h2>
<ul>
<li><strong>Backend</strong>: Spring Boot 3.4.0 ,Java 21</li>
<li><strong>Security</strong>: Spring Security with Role-based Access Control (RBAC)</li>
<li><strong>Logging</strong>: Log4j</li>
<li><strong>Database</strong>: Hsql (In memory database)</li>
<li><strong>Build Tool</strong>: Gradle 8+</li>
<li><strong>PDF Generation</strong>: iText (for lease history export)</li>
</ul>
<hr />
<h2>Setup Instructions</h2>
<h3>Prerequisites</h3>
<ul>
<li>Java 17 or higher</li>
<li>Gradle 8+</li>
</ul>
<h3>Steps</h3>
<ol>
<li>
<p>Clone the repository:</p>
<pre><code class="language-bash">git clone https://github.com/trimblecars/TrimbleCars.git
cd TrimbleCars
</code></pre>
</li>
<li>
<p>Uncomment and Configure google and github client id and secret in</p>
<pre><code class="language-bash">src/main/resources/security.yml

</code></pre>
</li>
<li>
<p>Build using gradle: (Gradle 8+ and JDK 17+)</p>
<pre><code class="language-bash">gradle -Dorg.gradle.java.home=/path/to/java17+ clean build

</code></pre>
</li>
<li>
<p>Run the extracted Jar.</p>
<pre><code class="language-bash">cd build/libs
java -jar TrimbleCars-0.0.1-SNAPSHOT.jar 

</code></pre>
</li>
<li>
<p>Access the application</p>
<pre><code class="language-bash">http://localhost:8888/login

</code></pre>
</li>
<li>
<p>Login with github or google</p>
</li>
<li>
<p>Test the apis in postman</p>
</li>
</ol>
