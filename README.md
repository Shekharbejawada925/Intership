# Intership
import requests
from bs4 import BeautifulSoup
import csv
import time

def scrape_olx_car_covers():
    """
    Scrapes search results for 'Car Cover' from OLX India and saves them to a CSV file.
    """
    url = "https://www.olx.in/items/q-car-cover"
    
    # It's good practice to send a User-Agent header to identify your client
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36'
    }

    try:
        print(f"Fetching data from {url}...")
        response = requests.get(url, headers=headers)
        response.raise_for_status()  # This will raise an exception for HTTP errors (4xx or 5xx)
    except requests.exceptions.RequestException as e:
        print(f"Error fetching the URL: {e}")
        return

    soup = BeautifulSoup(response.content, 'html.parser')
    
    # Note: Website structures change. These selectors were identified by inspecting
    # the OLX page structure and might need updating if the site is redesigned.
    # The main container for all ad listings.
    results_container = soup.find('ul', {'data-aut-id': 'itemsList'})

    if not results_container:
        print("Could not find the main listings container. The website structure may have changed.")
        return
        
    # Find all individual ad listings within the container.
    items = results_container.find_all('li', {'data-aut-id': 'itemBox'})
    
    if not items:
        print("No items found. The listing selector might be incorrect or there are no results.")
        return

    print(f"Found {len(items)} items. Preparing to write to CSV...")
    
    scraped_data = []
    for item in items:
        try:
            title_element = item.find('span', {'data-aut-id': 'itemTitle'})
            price_element = item.find('span', {'data-aut-id': 'itemPrice'})
            location_element = item.find('span', {'data-aut-id': 'item-location'})
            link_element = item.find('a', href=True)

            # Extract text and clean it up
            title = title_element.text.strip() if title_element else 'N/A'
            price = price_element.text.strip() if price_element else 'N/A'
            location = location_element.text.strip() if location_element else 'N/A'
            
            # Construct the full URL for the item link
            base_url = "https://www.olx.in"
            link = base_url + link_element['href'] if link_element else 'N/A'

            scraped_data.append({
                'Title': title,
                'Price': price,
                'Location': location,
                'Link': link
            })
        except AttributeError:
            # Skip item if it's missing expected elements (e.g., it's a sponsored ad with a different layout)
            continue
            
    # Write the data to a CSV file
    output_filename = 'olx_car_covers.csv'
    with open(output_filename, 'w', newline='', encoding='utf-8') as csvfile:
        fieldnames = ['Title', 'Price', 'Location', 'Link']
        writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
        
        writer.writeheader()
        writer.writerows(scraped_data)
        
    print(f"Successfully saved {len(scraped_data)} results to {output_filename}")

if __name__ == '__main__':
    scrape_olx_car_covers()

