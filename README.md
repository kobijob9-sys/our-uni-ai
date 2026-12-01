
async function searchLibrary() {
    const query = librarySearch.value.trim();
    const fromYear = libraryFromYear.value.trim();
    const toYear = libraryToYear.value.trim();

    if (!query) {
        libraryStatus.textContent = "Please enter a topic, title or keyword to search.";
        librarySearch.focus();
        return;
    }

    if (
        (fromYear && !/^\d{4}$/.test(fromYear)) ||
        (toYear && !/^\d{4}$/.test(toYear))
    ) {
        libraryStatus.textContent = "Please enter publication years using four digits.";
        return;
    }

    if (fromYear && toYear && Number(fromYear) > Number(toYear)) {
        libraryStatus.textContent = "The starting year cannot be later than the ending year.";
        return;
    }

    librarySearchBtn.disabled = true;
    librarySearchBtn.textContent = "Searching...";
    libraryStatus.textContent = "Searching academic databases. Please wait...";
    libraryProviders.innerHTML = "";
    libraryResults.innerHTML = "";

    try {
        const params = new URLSearchParams({ q: query });

        if (fromYear) params.set("fromYear", fromYear);
        if (toYear) params.set("toYear", toYear);

        const response = await fetch(
            WORKER_URL + "library/search?" + params.toString()
        );

        const data = await response.json();

        if (!response.ok) {
            throw new Error(data.error || "Library search failed: HTTP " + response.status);
        }

        if (!data || !Array.isArray(data.resources)) {
            throw new Error("The library returned an invalid resource list.");
        }

        // Display the status of each connected academic database.
        if (Array.isArray(data.providers)) {
            data.providers.forEach(source => {
                const badge = document.createElement("span");
                badge.className = "library-provider";
                badge.textContent =
                    source.provider + ": " +
                    (source.success ? "Available" : "Temporarily unavailable");

                libraryProviders.appendChild(badge);
            });
        }

        // Apply publication-year filtering to the actual returned records.
        const resources = data.resources.filter(resource => {
            const year = Number(resource.year);

            if (!Number.isFinite(year)) {
                return !fromYear && !toYear;
            }

            if (fromYear && year < Number(fromYear)) return false;
            if (toYear && year > Number(toYear)) return false;

            return true;
        });

        if (resources.length === 0) {
            libraryStatus.textContent =
                "No publications matched your selected years. Try a broader date range or remove the year filters.";
            return;
        }

        // Display every matching academic resource.
        resources.forEach(resource => {
            libraryResults.appendChild(createLibraryResult(resource));
        });

        const unavailable = Array.isArray(data.providers)
            ? data.providers.filter(source => !source.success).length
            : 0;

        libraryStatus.textContent =
            "Found " + resources.length +
            " academic resources for \"" + query + "\"." +
            (unavailable
                ? " Some databases are temporarily unavailable."
                : " All connected databases responded successfully.");

    } catch (error) {
        libraryStatus.textContent =
            "Unable to complete the academic search: " + error.message;

    } finally {
        librarySearchBtn.disabled = false;
        librarySearchBtn.textContent = "Search";
    }
}

librarySearchBtn.addEventListener("click", searchLibrary);

librarySearch.addEventListener("keydown", event => {
    if (event.key === "Enter") {
        event.preventDefault();
        searchLibrary();
    }
});

libraryFromYear.addEventListener("keydown", event => {
    if (event.key === "Enter") {
        event.preventDefault();
        searchLibrary();
    }
});

libraryToYear.addEventListener("keydown", event => {
    if (event.key === "Enter") {
        event.preventDefault();
        searchLibrary();
    }
});
