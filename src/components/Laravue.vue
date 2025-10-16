<script setup>
import axios from "axios";

axios
  .get("http://localhost:8000/api/api")
  .then((response) => console.log(response))
  .catch((error) => console.error(error));
</script>
