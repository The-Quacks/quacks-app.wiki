<table>
  <tr>
    <td colspan="2" align="center"><strong>Event</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Hold time, location, description, and activities related to a single event</p>
      <p>Allow user to signup for an event and add them to the applicant list</p>
      <p>Hold QR Code information</p>
    </td>
    <td>
      <p>Facility</p>
      <p>ApplicantList</p>
      <p>Organizer</p>
      <p>User</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>User</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Contain device id, location, and profile of a specific user</p>
    </td>
    <td>
      <p>UserProfile</p>
      <p>AdministratorRole</p>
      <p>OrganizerRole</p>
      <p>EntrantRole</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>AdministratorRole</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Give a user specific administrator privileges</p>
    </td>
    <td>
      <p>Database</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>OrganizerRole</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Give a user specific organizer privileges</p>
      <p>Contains events managed by an organizer</p>
    </td>
    <td>
      <p>EventList</p>
      <p>Database</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>EntrantRole</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Give a user specific entrant privileges</p>
      <p>Contain list of events applied to</p>
    </td>
    <td>
      <p>EventList</p>
      <p>Database</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>LotterySystem</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Randomly select an applicant or multiple from an applicant list</p>
    </td>
    <td>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>ApplicantList</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Hold a list of applicants for an event</p>
      <p>Limit the number of applicants that can join</p>
    </td>
    <td>
      <p>LotterySystem</p>
      <p>User</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>UserProfile</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Hold the name, email, phone number, and image related to a specific user</p>
    </td>
    <td>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>EventList</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Hold a list of multiple different events</p>
      <p>Contain events related to a specific theme or filter</p>
    </td>
    <td>
      <p>Event</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>Facility</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Hold location, restrictions, details, and capacity regarding a specific facility</p>
    </td>
    <td>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" align="center"><strong>Database</strong></td>
  </tr>
  <tr>
    <td><strong>Responsibilities</strong></td>
    <td><strong>Collaborators</strong></td>
  </tr>
  <tr>
    <td>
      <p>Act as an interface to interact with database models</p>
      <p>Allow administrators to remove events, profiles, facilities, and images</p>
      <p>Allow organizers to add facilities and events</p>
      <p>Allow users to add profiles and images</p>
    </td>
    <td>
      <p>EventList</p>
    </td>
  </tr>
</table>