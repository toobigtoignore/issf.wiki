## Miscellaneous details

### Profile Percentage

The percentage for an ISSF profile is calculated as the number of fields filled, divided by the number of total fields (32), multiplied by 100 to get it as a whole number percentage.

Code (apps/details/views.py, lines 1148-1155):

```python
# make sure same attributes with different values aren't counted more than once
seen_fields = set()
for field in main_attributes_formset.cleaned_data:
    if (field['attribute'] not in seen_fields) and is_filled(field):
        fields_filled += 1
        seen_fields.add(field['attribute'])

percentage = (fields_filled / total_fields) * 100
```