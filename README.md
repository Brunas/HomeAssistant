# Home Assistant Blueprints for AWTRIX NG

Choose the blueprint for what you want to show on your AWTRIX NG display. Both use Home Assistant's MQTT integration.

| Blueprint | What it shows | Home Assistant inputs |
| --- | --- | --- |
| [AWTRIX Calendar Notifier](#awtrix-calendar-notifier) | Upcoming events, such as bin collection reminders | A calendar entity |
| [AWTRIX Electricity Prices](#awtrix-electricity-prices) | The current electricity price and a six-hour graph | Today's and tomorrow's 15-minute price sensors |

## AWTRIX Calendar Notifier

Shows the next calendar event's title and start time. It checks every five minutes and starts showing the reminder within the lead time you choose. You can assign an icon and a melody to each event title.

[![Import the AWTRIX Calendar Notifier blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBrunas%2FHomeAssistant%2Fmaster%2Fblueprints%2Fautomation%2Fawtrix_calendar_notifier.yaml)

### Calendar setup

1. Import the blueprint and create an automation from it. Select your AWTRIX NG display and calendar entity. The original setup used Google Calendar for bin collection reminders.
2. Set **Number of Hours before Event** to control when reminders begin.
3. To add icons, upload them to `/ICONS` and map event titles to icon names in **An event message-to-icon name map**.
4. To add sound, upload melodies to `/MELODIES` and map event titles to sound names in **An event message-to-sound name map**. The sound plays during the five minutes before the event starts.

## AWTRIX Electricity Prices

Shows the current price and up to 24 consecutive 15-minute intervals, starting with the current interval. The graph continues past midnight when tomorrow's prices are available. The price text and graph use your configured color thresholds.

[![Import the AWTRIX Electricity Prices blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBrunas%2FHomeAssistant%2Fmaster%2Fblueprints%2Fautomation%2Fawtrix_electricity_prices.yaml)

### Electricity price setup

1. With Nord Pool configured in Home Assistant, save the tariff macro below as `/config/custom_templates/electricity.jinja` and adapt the rates and tariff hours to your plan.
2. Add the **Electricity Prices Today** and **Electricity Prices Tomorrow** template sensors below. Each exposes a `prices` attribute with the 15-minute prices in EUR/kWh.
3. Import the blueprint and create an automation from it. Select your AWTRIX NG display and set **Prices Today Sensor** and **Prices Tomorrow Sensor** to the two template sensors. Keep **Prices Attribute** set to `prices` for these examples.
4. Set the display unit, multiplier, price colors, and icon. For EUR/kWh input, the default multiplier of `100` displays the price in cents.
5. To use the default icon, download [54077.gif from LaMetric](https://developer.lametric.com/content/apps/icon_thumbs/54077.gif) and upload it through **Icons → Add** in the AWTRIX NG web UI. Keep **Icon** set to `54077`.

<details>
<summary>Tariff macro for electricity.jinja</summary>

The example uses a VAT multiplier of `1.21` and daytime and nighttime margins of `0.15409` and `0.09601` EUR/kWh. The margins already include VAT. It applies the night tariff all weekend and on weekdays from 00:00 to 08:00 in summer or 23:00 to 07:00 in winter.

```jinja
{# /config/custom_templates/electricity.jinja #}

{% macro calculate_electricity_price(raw_price, dt) %}
  {% set vat = 1.21 %}
  {% set day_m = 0.15409 %}
  {% set night_m = 0.09601 %}

  {% set price_with_vat = (raw_price / 1000) * vat %}
  {% set local_dt = dt | as_local %}
  {% set hour = local_dt.hour %}
  {% set is_weekend = local_dt.isoweekday() >= 6 %}
  {% set is_summer = local_dt.timetuple().tm_isdst > 0 %}

  {% if is_weekend %}
    {{ (price_with_vat + night_m) | round(3) }}
  {% elif is_summer %}
    {{ (price_with_vat + (night_m if hour < 8 else day_m)) | round(3) }}
  {% else %}
    {{ (price_with_vat + (day_m if 7 <= hour < 23 else night_m)) | round(3) }}
  {% endif %}
{% endmacro %}
```

</details>

<details>
<summary>Required Nord Pool template sensors</summary>

In **Developer Tools → Actions**, select `nordpool.get_prices_for_date` and your Nord Pool entry, then switch to YAML mode to find the `config_entry` value. Replace both `YOUR_CONFIG_ENTRY_ID` placeholders and both `LT` region codes as needed. If you already have a `template:` section, add the list item to it.

```yaml
template:
  - trigger:
      - platform: time_pattern
        hours: "/1"
      - platform: homeassistant
        event: start
    action:
      - action: nordpool.get_prices_for_date
        data:
          config_entry: "YOUR_CONFIG_ENTRY_ID"
          date: "{{ now().date() }}"
        response_variable: today_raw
      - action: nordpool.get_prices_for_date
        data:
          config_entry: "YOUR_CONFIG_ENTRY_ID"
          date: "{{ (now() + timedelta(days=1)).date() }}"
        response_variable: tomorrow_raw
    sensor:
      - name: "Electricity Prices Today"
        unique_id: "electricity_prices_today"
        state: "{{ now().strftime('%Y-%m-%d') }}"
        attributes:
          prices: >
            {% from 'electricity.jinja' import calculate_electricity_price %}
            {% set ns = namespace(items=[]) %}
            {% for item in today_raw.get('LT', []) %}
              {% set final_p = calculate_electricity_price(item.price, as_datetime(item.start)) %}
              {% set ns.items = ns.items + [final_p | float] %}
            {% endfor %}
            {{ ns.items }}
      - name: "Electricity Prices Tomorrow"
        unique_id: "electricity_prices_tomorrow"
        state: "{{ (now() + timedelta(days=1)).date() }}"
        attributes:
          prices: >
            {% from 'electricity.jinja' import calculate_electricity_price %}
            {% set ns = namespace(items=[]) %}
            {% for item in tomorrow_raw.get('LT', []) %}
              {% set final_p = calculate_electricity_price(item.price, as_datetime(item.start)) %}
              {% set ns.items = ns.items + [final_p | float] %}
            {% endfor %}
            {{ ns.items }}
```

</details>

<details>
<summary>Optional current-price sensors</summary>

These sensors expose the current hourly price and the current 15-minute price as entities. Add the following list items to the same `template:` section. Replace `sensor.nord_pool_lt_dabartine_kaina` with your hourly Nord Pool sensor in EUR/kWh.

```yaml
  - sensor:
      - name: "Current Hourly Electricity Price with Tariffs"
        unique_id: "sensor.current_hourly_electricity_price_with_tariffs"
        unit_of_measurement: "EUR/kWh"
        state: >
          {% from 'electricity.jinja' import calculate_electricity_price %}
          {% set raw = states('sensor.nord_pool_lt_dabartine_kaina') | float(0) %}
          {{ calculate_electricity_price(raw * 1000, now()) }}

      - name: "Current 15min Electricity Price with Tariffs"
        unique_id: "sensor.current_15min_electricity_price_with_tariffs"
        unit_of_measurement: "EUR/kWh"
        state: >
          {% set prices = state_attr('sensor.electricity_prices_today', 'prices') %}
          {% if prices and prices | length >= 96 %}
            {% set idx = (now().hour * 4) + (now().minute // 15) %}
            {{ prices[idx] | float(0) | round(3) }}
          {% else %}
            {{ states('sensor.current_hourly_electricity_price_with_tariffs') }}
          {% endif %}
```

</details>

The electricity price automation is based on an earlier Nord Pool blueprint.
