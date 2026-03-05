import { Mistral } from '@mistralai/mistralai';
import dotenv from 'dotenv';

dotenv.config();

const client = new Mistral({
  apiKey: process.env.MISTRAL_API_KEY,
});

const messages = [
      {"role":"user","content":"Hello!"}
];

async function main() {
  const response = await client.beta.conversations.start({
    agentId: 'ag_019cbbfea297757daae21186e6d7db8d',
    inputs: messages,
  });
  console.log(response);
}

main();
