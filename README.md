import express from "express";
import dotenv from "dotenv";
import { Octokit } from "@octokit/rest";
import { createAppAuth } from "@octokit/auth-app";
import OpenAI from "openai";

dotenv.config();

const app = express();
app.use(express.json());

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

// GitHub Auth
const octokit = new Octokit({
  authStrategy: createAppAuth,
  auth: {
    appId: process.env.APP_ID,
    privateKey: process.env.PRIVATE_KEY,
    installationId: process.env.INSTALLATION_ID,
  },
});

// Webhook
app.post("/webhook", async (req, res) => {
  try {
    const event = req.headers["x-github-event"];

    if (event === "pull_request" && req.body.action === "opened") {
      const pr = req.body.pull_request;
      const owner = req.body.repository.owner.login;
      const repo = req.body.repository.name;
      const pull_number = pr.number;

      // Get PR files
      const files = await octokit.pulls.listFiles({
        owner,
        repo,
        pull_number,
      });

      let code = "";

      for (let file of files.data) {
        if (file.patch) {
          code += `\nFile: ${file.filename}\n${file.patch}\n`;
        }
      }

      // AI Review
      const ai = await openai.chat.completions.create({
        model: "gpt-4o-mini",
        messages: [
          {
            role: "user",
            content: `
You are a senior software engineer.

Analyze this pull request code and give:

1. Security issues
2. Performance issues
3. Code quality improvements

Be clear and practical.

Code:
${code}
`,
          },
        ],
      });

      const review = ai.choices[0].message.content;

      // Comment on PR
      await octokit.issues.createComment({
        owner,
        repo,
        issue_number: pull_number,
        body: `🤖 AI Code Review:\n\n${review}`,
      });
    }

    res.sendStatus(200);
  } catch (err) {
    console.error(err);
    res.sendStatus(500);
  }
});

app.get("/", (req, res) => {
  res.send("AI Reviewer Running 🚀");
});

app.listen(3000, () => console.log("Server running on 3000"));# top
app development
