
******POOJARI BOT******
Designing and building a bot to perform pooja.

***

</head>
<body>

<h1>Components and Mechanisms Table</h1>

<!-- Form to Add Rows -->
<form id="addRowForm">
  <input type="number" id="siNo" placeholder="SI No." required>
  <input type="text" id="mechanical" placeholder="Mechanical Part" required>
  <input type="text" id="electronics" placeholder="Electronic Part" required>
  <input type="text" id="mechanism" placeholder="Mechanism / Working Principle" required>
  <input type="url" id="link" placeholder="Link (URL)" required>
  <button type="submit">Add Row</button>
</form>

<!-- Table -->
<table id="componentsTable">
  <caption>Project Components and Working Principles</caption>
  <thead>
    <tr>
      <th rowspan="2">SI No.</th>
      <th colspan="2">Components or Parts Used</th>
      <th rowspan="2">Mechanism / Working Principle</th>
      <th rowspan="2">Links</th>
    </tr>
    <tr>
      <th>Mechanical</th>
      <th>Electronics</th>
    </tr>
  </thead>
  <tbody>
    <!-- Example initial rows -->
    <tr>
      <td>1</td>
      <td>Rotating Drum with Holes</td>
      <td>DC Motor</td>
      <td>Rotational motion used for flower shower</td>
      <td><a href="https://example.com" target="_blank">View</a></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Cam and follower</td>
      <td></td>
      <td>The cam and follower mechanism in a bell-ringing system is used to convert the rotary motion of a wheel or shaft into the reciprocating or oscillating motion required to strike the bell. </td>
      <td><a href="https://mr-iitkgp.vlabs.ac.in/exp/cam-follower-mechanism/theory.html#:~:text=Introduction,found%20in%20modern%20machinery%20today.">View</a></td>
    </tr>
    <tr>
      <td>3</td>
      <td>Gears</td>
      <td></td>
      <td>A simple gear set drives the centrifugal blower's impeller at high speed, creating the airflow </td>
      <td><a href="https://www.nif.org.in/innovation/flower-shower-machine/1175#:~:text=Innovator%20Profile,machine%20primarily%20for%20the%20Gurudwaras.">View</a></td>
    </tr>
    <tr>
      <td>4</td>
      <td>Motorised blower</td>
      <td></td>
      <td>A motorised blower for showering flowers works on the principle of converting mechanical energy into the kinetic and pressure energy of an airstream, which is then used to propel flower petals. </td>
      <td><a href="https://youtu.be/LAmOBJj9iHo?si=zVKSeozjoDdcB6qP">View</a></td>
    </tr>
    <tr>
      <td>5</td>
      <td>Conveyer belt</td>
      <td></td>
      <td>A conveyor belt mechanism for a flower shower involves a motorized belt system positioned over the idol that slowly releases petals by reaching the end of the conveyor and falling. This system ensures a continuous and even distribution of petals.  </td>
      <td><a href="https://www.youtube.com/shorts/GyalThtXQWo">View</a></td>
    </tr>
<tr>
      <td>6</td>
      <td>Air blown dispenser</td>
      <td></td>
      <td>The petals are fed into this air stream and conveyed through a flexible pipe or directed nozzle. The air pressure propels them upwards and outwards, creating the showering effect. </td>
      <td><a href="https://www.vkpak.com/what-is-filling-machine-and-how-it-works.html#:~:text=The%20product%20is%20held%20in%20a%20hopper,specific%20weight%20of%20product%20into%20the%20container.o">View</a></td>
    </tr>


  </tbody>
</table>

<script>
  // Handle form submission
  const form = document.getElementById('addRowForm');
  const tableBody = document.querySelector('#componentsTable tbody');

  form.addEventListener('submit', (e) => {
    e.preventDefault();

    const siNo = document.getElementById('siNo').value.trim();
    const mechanical = document.getElementById('mechanical').value.trim();
    const electronics = document.getElementById('electronics').value.trim();
    const mechanism = document.getElementById('mechanism').value.trim();
    const link = document.getElementById('link').value.trim();

    // Create new table row
    const newRow = document.createElement('tr');
    newRow.innerHTML = `
      <td>${siNo}</td>
      <td>${mechanical}</td>
      <td>${electronics}</td>
      <td>${mechanism}</td>
      <td><a href="${link}" target="_blank">View</a></td>
    `;

    tableBody.appendChild(newRow);
    form.reset();
  });
</script>

</body>
</html>
