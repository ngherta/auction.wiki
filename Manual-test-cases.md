<table>
  <thead>
    <tr>
      <th>Scenario</th>
      <th>Preconditions</th>
      <th>Action</th>
      <th>Expected results</th>
      <th>Failure condition</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Registration for users. User enters valid credentials.</td>
      <td>System is up and running</td>
      <td>User clicks on the register button</td>
      <td>User is redirected to the login page</td>
      <td>Incorrect or empty mandatory fields</td>
    </tr>
    <tr>
      <td>Betting system for auction. User enter a bid less than (last bid + 5%) or start price.</td>
      <td>System is up and running</td>
      <td>Enters incorrect bet and clicks on the betting button</td>
      <td>User can't click on button</td>
      <td>Incorrect mandatory field</td>
    </tr>
    <tr>
      <td>Create new auction. User enters invalid data.</td>
      <td>User is logged in</td>
      <td>User clicks on the create button</td>
      <td>User create new auction</td>
      <td>System is not running</td>
    </tr>
    <tr>
      <td>Update user data. User change required field on empty</td>
      <td>System is up and running</td>
      <td>User doesn't enter one of required fields and clicks on update button</td>
      <td>User receive an exception that field is empty</td>
      <td>Invalid entered data</td>
    </tr>
    <tr>
      <td>Admin blocks an user. This user can't login</td>
      <td>Need to have user and admin account</td>
      <td>Admin go to admin page and blocks an user</td>
      <td>User can't login</td>
      <td>Admin is user</td>
    </tr> 
  </tbody>
</table>