# Exploratory-Data-Analysis-EDA-Project
import org.kohsuke.github.GHRepository;
import org.kohsuke.github.GitHub;
import org.kohsuke.github.GitHubBuilder;

import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.util.LinkedHashMap;
import java.util.Map;

public class EDAProjectUploader {

    // Configuration constants
    private static final String OAUTH_TOKEN = "YOUR_GITHUB_PERSONAL_ACCESS_TOKEN";
    private static final String REPO_NAME = "Exploratory-Data-Analysis-EDA";
    private static final String REPO_DESCRIPTION = "Dataset analysis project focusing on statistical summaries, identifying correlations, and visual insights.";

    public static void main(String[] args) {
        try {
            // Establish connection
            GitHub github = new GitHubBuilder().withOAuthToken(OAUTH_TOKEN).build();
            String username = github.getMyself().getLogin();
            System.out.println("Authenticated as: " + username);

            // Fetch or create the EDA project repository
            GHRepository repository = getOrCreateRepository(github, username, REPO_NAME, REPO_DESCRIPTION);

            // Map local project artifacts to their intended GitHub directory structure
            Map<String, String> edaFiles = new LinkedHashMap<>();
            edaFiles.put("notebooks/eda_analysis.ipynb", "notebooks/eda_analysis.ipynb");
            edaFiles.put("reports/statistical_summary.txt", "reports/statistical_summary.txt");
            edaFiles.put("plots/correlation_matrix.png", "visualizations/correlation_matrix.png");

            // Execute batch upload
            for (Map.Entry<String, String> entry : ed
