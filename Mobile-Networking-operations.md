## Auction networking operations
<table>
  <thead>
    <tr>
      <th>Android component</th>
      <th>Path</th>
      <th>Backend endpoint</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
	<tr>
          <td>@GET("/api/auction")</td>
          <td>/api/auction</td>
          <td>AuctionEventController</td>
          <td>Get all auctions</td>
         </tr>
<tr>
          <td>@GET("/api/auction/{id}")</td>
          <td>/api/auction/{id}</td>
          <td>AuctionEventController</td>
          <td>Get auction by id</td>
         </tr>
  </tbody>
</table>

## User networking operations

<table>
  <thead>
    <tr>
      <th>Android component</th>
      <th>Path</th>
      <th>Backend endpoint</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
	<tr>
          <td>@GET("/api/auth/token/{token}")</td>
          <td>/api/auth/token/{token}</td>
          <td>TokenController</td>
          <td>Refresh token</td>
         </tr>
<tr>
          <td>@PUT("/api/users")</td>
          <td>/api/users</td>
          <td>UserController</td>
          <td>Update user</td>
         </tr>
<tr>
          <td> @GET("/api/settings/{userId}")</td>
          <td>/api/settings/{userId}</td>
          <td>SettingsController</td>
          <td>Get settings for user</td>
         </tr>
  </tbody>
</table>

## Auth networking operations

<table>
  <thead>
    <tr>
      <th>Android component</th>
      <th>Path</th>
      <th>Backend endpoint</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
	<tr>
          <td>@POST("/api/auth/signin")</td>
          <td>/api/auth/signin</td>
          <td>AuthController</td>
          <td>Login</td>
         </tr>
<tr>
          <td>@POST("/api/auth/signup")</td>
          <td>/api/auth/signup</td>
          <td>AuthController</td>
          <td>Register</td>
         </tr>
  </tbody>
</table>
