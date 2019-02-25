``` js
import React, { useEffect } from 'react';
import PropTypes from 'prop-types';
import { c } from 'ttag';
import { Label, Search, useSearch } from 'react-components';

const MyComponent = ({ onSearch }) => {
    const { keywords, set, reset } = useSearch('pikachu');
    const handleChangeInput = (event) => set(event.target.value); // Contains a debouncer, set keywords after 500ms

    useEffect(() => {
        onSearch(keywords);
    }, [keywords]);
    
    return (
        <>
            <Label htmlFor="pokemonSearch" onClick={reset}>{c('Label for pokemon component').t`Catch all`}</Label>    
            <Search 
                id="pokemonSearch" 
                value={keywords}
                onChange={handleChangeInput}
                placeholder={c('Placeholder for pokemon component').t`Search pokemon`} />
        </>
    );
};

MyComponent.propTypes = {
    onSearch: PropTypes.func.isRequired
};

MyComponent.defaultProps = {};

export default MyComponent;
```