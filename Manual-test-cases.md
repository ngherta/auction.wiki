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
      <td>Betting system for auction. User try to make a bid when auction has status FINISHED or EXPECTATION</td>
      <td>Auction event must have status EXPECTATION or FINISHED</td>
      <td>User clicks on the betting button</td>
      <td>User receive an exception that this auction is not ACTIVE</td>
      <td>Incorrect status</td>
    </tr>
  </tbody>
</table>